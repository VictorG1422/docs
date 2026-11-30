## Which instruments/underlyings does this support?

**Nothing in this codebase is hardcoded to NIFTY/BANKNIFTY.** They are
used throughout as the *running examples* (they're the most liquid NSE
F&O underlyings and what the docs' illustrations use), but every
layer is driven entirely by whatever instrument data you actually
synchronize from Kite (`InstrumentSyncService`/`sync_instruments()`,
Phase 4) into PostgreSQL -- never by a fixed list baked into the code:

- **Underlying discovery** (`UnderlyingDiscoveryService.is_supported()`/
  `discover()`, Phase 5) checks the *real synchronized data* -- there is
  no hardcoded allowlist. Any underlying with synced F&O instruments
  (NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY, or single-stock F&O like
  RELIANCE/TCS/INFY/...) is automatically "supported".
- **Expiries** (`ExpiryService`) read the actual synced expiry dates --
  never assume a weekly cycle. This matters because most single-stock
  F&O only has *monthly* expiries (no weekly), unlike NIFTY/BANKNIFTY.
- **Strikes** (`OptionChainService`, `OptionSelector`) are read from the
  actual synced strike ladder for that underlying+expiry, and ATM/OTM/ITM
  offsets are applied as list-index steps into that real ladder -- never
  a hardcoded price step. This matters because strike spacing varies
  enormously across underlyings (NIFTY: 50, BANKNIFTY: 100, many
  lower-priced stocks: 2.5/5/10/20).
- **Lot size** (`Instrument.lot_size`, used by `PositionSizer`) always
  comes from the synced instrument row -- never a hardcoded NIFTY/
  BANKNIFTY lot size. Lot sizes vary drastically per stock.
- **Patterns/indicators/scoring** (`patterns.py`/`scoring.py`) operate on
  generic OHLCV `Candle` data -- nothing about them is index-specific.
  `oi_buildup` works identically for index or single-stock F&O (both
  report open interest).
- **Risk engine/position sizing** (`RiskPolicy`/`RiskEngine`/
  `PositionSizer`) are entirely config- and instrument-driven -- no
  underlying-specific branches anywhere.

**What you'd actually need to do to trade a new underlying/stock**:
sync its F&O instruments (`sync_instruments()`), construct a
`StrategyConfig` with that underlying's own `instrument_token` (its
futures contract is usually the best token to evaluate candles against),
and construct/`start()` a `StrategyEngine` (+ optionally an
`OptionSelector`/`RiskEngine`) for it -- exactly the same steps as for
NIFTY/BANKNIFTY. Running multiple underlyings simultaneously just means
one `StrategyEngine` instance per underlying+timeframe (the framework
was always designed this way; nothing is a process-wide singleton tied
to one underlying).

**Known gaps if you extend to less-liquid single-stock F&O** (these
don't affect NIFTY/BANKNIFTY today, but matter more for illiquid names):
option bid/ask-spread and open-interest/volume liquidity thresholds are
not yet implemented anywhere (`models/tick.py`'s `bid`/`ask` fields exist
but are unpopulated/unused) -- see
[Safety Mechanisms & Roadmap](safety-and-limitations.md#what-remains-to-be-implemented).
Trade responsibly and validate liquidity yourself before extending
beyond the most liquid names.

## Architecture & data flow

!!! tip "Looking for the step-by-step pipeline?"
    See [Flow & Worked Examples](flow-and-examples.md) for a diagram and
    four concrete walkthroughs of how a price tick becomes a trade. This
    section covers the *design decisions* behind that pipeline instead of
    repeating the steps.

**`Application` owns the market-hours state machine, and selects one of
two configured modes.** `Application` wires a `BaseStrategy` through
`StrategyEngine`, `RiskEngine`, and `OrderExecutionEngine`; the strategy
engine emits validated, persisted signals, and the runtime hands those
signals to risk and execution. `APP_MODE` is `paper` or `live` only --
there is no "backtest" startup mode; a backtest is always triggered on
demand from the dashboard, using its own isolated SQLite + Redis and
simulated clock, independent of whether a paper/live runtime is active
(see [Flow, Strategy Logic & Diagrams](flow-and-examples.md)). A
background supervisor thread inside `Application` drives
`STARTING -> WAITING_FOR_MARKET -> WARMING_UP -> RUNNING -> MARKET_CLOSED`
(and `ERROR_RETRY`) for the life of the process -- the process itself
never exits because NSE is closed.

Two strategies are selectable: `technical_scoring` (a regime-state-machine
plus independent-trigger/filter system with no score threshold at all);
and `no_op`, which deliberately disables signal generation. Neither
implementation, nor a passing test suite, is a claim that either strategy
is approved for production; see
[Safety Mechanisms & Roadmap](safety-and-limitations.md).

The dashboard's Redis-backed order-entry switch is shared by paper, live,
and a running backtest. Pausing blocks entry signals/orders at both
runtime and final execution checks. Protective exits and
dashboard-admin-authenticated manual exits remain available. Live
submission still requires the separate environment, mode, credential, and
`ORDER_EXECUTION_ENABLED` safeguards.

Risk-approved index CE/PE entries with distinct signals can create separate
entry lots for one contract (subject to the idea-clustering cap described
in [Flow, Strategy Logic & Diagrams](flow-and-examples.md#5-the-risk-engine-an-ordered-gauntlet-not-a-single-check));
same-signal repeats remain deduplicated and open EQ duplicates remain
blocked. Live lots are persisted separately and reconciled against the
broker's net instrument exposure. Paper/backtest portfolios also keep
per-entry lots, so each lot retains its own protective levels and
manual-exit selector.

Key design decisions behind the real pipeline:

- **Broker abstraction** (`broker/base.py::Broker`): the rest of the app
  never imports `kiteconnect` directly outside the `broker/` package.
  Swapping brokers later would mean writing one new adapter, not
  rewriting the strategy/risk/execution layers.
- **A strategy only ever returns an opinion, never places an order**
  (`strategy/base.py::BaseStrategy`): `evaluate()` takes a read-only
  snapshot of the market and returns `BUY`, `SELL`, or `None`. It has no
  access to the broker, the database, or Redis -- which makes a strategy
  trivial to unit-test and impossible to accidentally wire into live
  order submission. Placing a real order requires a persisted,
  risk-approved `TradeIntent` *and* the independent gates
  `ORDER_EXECUTION_ENABLED=true`, `APP_ENV=production`, and
  `APP_MODE=live`. Missing any gate prevents real order submission.
- **Storage is split by how fast and how durable the data needs to be**:
  PostgreSQL holds everything that must survive a restart and be
  auditable (orders, positions, trades, signals, instruments); Redis
  holds everything that's read constantly but can be safely rebuilt
  (latest ticks, locks, duplicate-signal guards); S3 is for bulk
  snapshots. Raw high-frequency ticks are deliberately **not** written to
  PostgreSQL -- only completed candles are.
- **Every displayed/exported number is rounded once, at the edge**
  (`utils/formatting.py::round2()`/`format2()`, 2 decimal places,
  `ROUND_HALF_UP`): indicator math, scoring, the cost model, and the risk
  engine all compute at full precision; rounding only ever happens when a
  value is about to be logged, returned from the API, shown in the UI, or
  written into an export cell.


## Repository layout

```
trading_platform/
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt            # runtime deps (used by Dockerfile)
├── requirements-dev.txt        # + pytest/ruff for local development
├── pyproject.toml              # canonical package + tool configuration
├── Dockerfile
├── alembic.ini                 # migrations config
├── migrations/                 # Alembic migrations (schema evolution)
│   ├── env.py
│   ├── script.py.mako
│   └── versions/               # 0001–0029 (apply with: alembic upgrade head)
│       ├── 0001_initial_schema.py
│       ├── 0002_instrument_discovery_indexes.py
│       ├── ...
│       └── 0029_seed_watchlist_max_lots_and_one_lot_mode.py
├── config/
│   ├── __init__.py
│   └── settings.py             # env-driven Settings (pydantic-settings)
├── src/trading_system/
│   ├── main.py                  # application entry point (no HTTP server)
│   ├── application.py           # Application: lifecycle + market-hours supervisor
│   ├── app_state.py             # AppState enum + status store (GET /api/status)
│   ├── health.py                # named health-check registry
│   ├── broker/                  # Kite abstraction (REST + WebSocket)
│   ├── market_data/             # tick processing, instruments, option chain, pivot levels, NSE holidays
│   ├── strategy/                # BaseStrategy, regime state machine, triggers, filters, scoring
│   ├── execution/               # paper/live execution, order execution engine, exit intents
│   ├── risk/                    # risk engine, policy, position sizing, circuit breaker
│   ├── backtest/                # backtest engine, portfolio, export, entry-trigger watcher
│   ├── scalp/                   # 1-min scalp scanner, live service, backtest layer
│   ├── reconciliation/          # order/position reconciliation engine and policy
│   ├── storage/                 # PostgreSQL / Redis / S3 clients
│   │   ├── postgres.py
│   │   ├── redis/               # pooled client, key builder, state/lock/dedup/cache stores
│   │   ├── s3.py
│   │   └── db/                  # ORM models, repositories, maintenance
│   ├── models/                  # Tick, Instrument, Signal, Order, Position, TradeIntent
│   ├── utils/                   # logging, market-time helpers, formatting (2dp output rule)
│   └── exceptions/              # typed exception hierarchy
├── src/dashboard/               # standalone dashboard app and API
│   ├── main.py                  # `python -m dashboard.main`
│   ├── app.py                   # app factory, routes and page rendering
│   ├── dependencies.py          # database/cache/broker API dependencies
│   ├── queries.py               # bounded read queries for dashboard routes
│   ├── serialization.py         # ORM-row-to-JSON conversion helpers
│   └── routers/                 # backtests, dashboard, exports, health, market, reconciliation, risk, trading
├── scripts/
│   ├── download_instruments.py  # sync NSE/NFO instrument master from Kite
│   ├── health_check.py          # CLI: check Postgres/Redis/Kite and exit non-zero on failure
│   ├── backtest.py              # CLI backtest runner
│   ├── paper_trade.py           # CLI paper trading runner
│   ├── reconcile.py             # CLI manual reconciliation (--scope all|orders|positions)
│   ├── live_monitor.py          # live session monitor
│   ├── scalp_scan.py            # standalone scalp scanner CLI
│   ├── db_maintenance.py        # post-close PostgreSQL cleanup
│   ├── migrate_watchlists_to_tokens.py  # one-time symbol → token migration
│   └── run_dashboard.py         # compatibility shim for `python -m dashboard.main`
├── tests/
│   ├── conftest.py
│   ├── unit/
│   └── integration/
├── data/                        # local scratch data (gitignored contents)
└── logs/                        # local logs (gitignored contents)
```

Generated data and logs are gitignored.
