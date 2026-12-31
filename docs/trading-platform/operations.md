# Operations

## Running the algorithm

```powershell
.\.venv\Scripts\Activate.ps1
python -m trading_system.main
```

`python -m trading_system.main` starts only the configured algorithm. It
loads secrets and validated PostgreSQL settings, synchronizes required
instruments once per IST calendar day per exchange, then runs paper or
live mode (`APP_MODE` — there is no "backtest" startup mode). Migration
`0021` stores each exchange's last successful sync date. The explicit
`python scripts/download_instruments.py` command still forces a refresh.
It does not start an HTTP server. Runtime values are managed in
PostgreSQL; there are no mode, strategy, instrument, or date command-line
arguments.

**The process does not exit at market close.** At 15:30 IST (or whenever
NSE is otherwise closed — weekend, holiday, before 09:15), the running
paper/live workflow is stopped cleanly and the process moves into
`WAITING_FOR_MARKET`, staying alive with the dashboard/API fully
available, and automatically resumes the workflow at the next session
open with no restart needed. See
[Flow, Strategy Logic & Diagrams](flow-and-examples.md#1-the-process-never-exits-because-the-market-is-closed)
for the full state machine and `GET /api/status` for the live snapshot.
`Ctrl+C`/`SIGTERM` is still the only way to actually stop the process.
Backtests run independently of this and are never cut off by it.

At startup, the algorithm fetches the NSE trading-holiday calendar for CM
and FO from NSE and upserts it into PostgreSQL. If NSE is unreachable or
returns invalid data, it uses the last persisted calendar plus the static
fallback; a holiday-service failure alone does not stop trading startup.
Migration `0017` creates the holiday table. NSE calendar maintenance
applies to the algorithm process; a dashboard-only process does not sync it.
The dashboard reads cached rows through `GET /api/holidays/today` and shows
CM/FO descriptions in a banner when today is a holiday; it does not request
the NSE API itself. The **Market Holidays** page (`/holidays`) lists all
cached dates, segments, descriptions, and sync timestamps from
`GET /api/holidays`.

## Running the dashboard separately

```powershell
.\.venv\Scripts\Activate.ps1
python -m dashboard.main
```

The dashboard serves its UI and API at `http://127.0.0.1:8000/` by default.
Run it in its own terminal or container; it reads the same PostgreSQL and
Redis configuration as the algorithm and can run while the algorithm is
stopped. Dashboard setting changes are saved to PostgreSQL and take effect
when the algorithm next starts. `GET /api/runtime` reports that the runtime
is managed separately; use Backtests, Paper Sessions, logs, and health
checks for persisted status. The detached dashboard does not submit orders;
manual position exits are unavailable there.

`scripts/run_dashboard.py` is a compatibility shim for
`python -m dashboard.main`. An invalid database runtime configuration stops
the algorithm process while leaving the separately running dashboard
available to correct it.

If saving an options watchlist returns HTTP 422 with a missing CE/PE
contracts message, synchronize NSE and NFO instrument data with
`python scripts/download_instruments.py` and confirm both option types
exist at a common eligible expiry. A rejected save leaves the previous
setting unchanged.

Configured paper mode runs all selected watchlist instruments in one parent
session, with one audit UUID, cash portfolio, capital pool, and risk budget.
Each instrument still has its own strategy engine and timeframe. A stopped
parent session is archived when restarted. Older per-instrument sessions
with open positions or pending orders prevent automatic consolidation; reconcile
or close those exposures first. A record still marked `RUNNING` blocks restart.

The Paper Sessions list links to `/paper-sessions/{session_id}` for portfolio
metrics, open positions, pending orders, completed trades and signal scores,
equity history, near-miss diagnostics, and signal/risk/order audit. New paper
signals and diagnostics carry an immutable session ID; unrelated sessions and
live records are excluded. Both OPTIONS and EQUITY save snapshots after
processed candles/fills and at shutdown. Equity restarts retain their saved
completed-trade history; historical snapshots with incomplete trade details
show unavailable derived statistics. Processing errors remain visible after
shutdown. Metrics are portfolio-lifetime snapshots, not guaranteed real-time
quotes; Sharpe/Sortino use the existing 252-period annualization convention.

The Paper Sessions list supports **multi-select checkboxes**. Selecting
sessions enables:

- **Export selected** — downloads a full multi-sheet XLSX for one session,
  or a ZIP of one XLSX per session for multiple. Each XLSX has eight sheets:
  Session Summary, Configuration, Trades, Open Positions, Pending Orders,
  Equity Curve, Scoring Diagnostics, and Signal & Order Audit. Available
  via `GET /api/paper-sessions/export?ids=<uuid>[&ids=<uuid>...]`.
- **Delete selected** — bulk-deletes all eligible sessions (stopped/errored,
  no open positions or pending orders) in one request via
  `POST /api/paper-sessions/bulk-delete`. Sessions that cannot be deleted
  are listed with reasons; eligible ones are removed regardless.

The session detail page also has an **Export full session** button in the
toolbar (same XLSX as the per-session export above).

Protected session deletion removes only a stopped session snapshot and its
near-miss diagnostics. It refuses active sessions, open portfolios, and
pending orders, and preserves shared signals/orders/risk records. Historical
sessions without the newer snapshot and ownership fields cannot supply all
details retroactively. Restart the paper runtime to collect the richer data;
the detached dashboard never starts or stops trading. Only unlinked legacy
signals and terminal, unfilled legacy orders can be hard-deleted; algorithm-
linked/fill-history records remain protected audit history.

WebSocket startup is visible at INFO level: `KITE_WS_CONNECT_ATTEMPT`,
`KITE_WS_CONNECTED`, `KITE_WS_SUBSCRIBE_ATTEMPT`, then
`KITE_SUBSCRIPTION_UPDATED`. The subscription update confirms the client
sent the commands, not a broker acknowledgement; a received tick verifies
delivery. `KITE_CONNECTED` alone confirms REST authentication only. A
paper-session startup failure occurs before WebSocket subscription, so
DEBUG mode does not produce a connection attempt in that case.
Kite Connect 5.x pins Autobahn 19.11.2; keep Twisted below 25.0 for
compatibility. Twisted 26.4.0 produced repeated WebSocket 1006 closures,
while 24.11.0 connected successfully in the same environment. Log
timestamps are shown in IST (+05:30). Ctrl+C invokes application shutdown,
unsubscribes tokens, dispatches the close call on Twisted's reactor thread,
and waits briefly for the close callback before aborting the local transport
if the peer does not complete the handshake.

The WebSocket uses hostname-aware TLS (SNI) and the operating system's
trusted CA certificates, with certificate and hostname verification enabled.
Kite's generic Twisted TLS context can fail with code `1006` even when REST
authentication succeeds; on Windows, Twisted's default CA lookup can also
differ from Python's system trust store. Startup timeout cleanup runs on the
reactor thread, stops retries, and disconnects unfinished connectors. An
explicitly disabled reconnect setting allows no retries. A failed startup
still stops paper sessions rather than operating without market data.
When Kite exhausts its bounded reconnect attempts, the live and paper
runtimes recreate the WebSocket and resend the active subscription set on
their recovery cycle. `Application.health()` reports `market_data_feed`
separately from Kite REST authentication, so a valid REST session no longer
masks a dead tick feed. Verify a received tick after recovery; a subscription
command is not proof of tick delivery.

## Trading profiles

The options watchlist uses the intraday profile: BUY signals select a CE,
SELL signals select a PE, and open option positions are squared off at
`OPTIONS_INTRADAY_SQUARE_OFF_TIME` (default `15:00` IST; later values are
normalized to 15:00). The equity
watchlist uses a long-only swing profile: daily candles, CNC delivery,
ATR stop at `2.0x` with a `5%` fallback when ATR history is insufficient,
and a target at `2R`. An equity SELL closes an existing long; it never
opens a short. Swing positions are retained across paper-process restarts.
For daily candles, the regime state machine and triggers run on the daily
bars themselves; F2 (higher-timeframe confirmation) falls back to a
pass-through when no strictly-higher confirmation timeframe is configured,
since the default intraday confirmation set (15m/30m/60m/4h/daily) doesn't
add confirmation above a daily primary interval.

The profile values are editable under Trading & risk settings and are
stored in PostgreSQL. Run the migrations before starting this version;
`0015` adds durable paper-session portfolio state and `0016` seeds these
profile defaults without overwriting existing settings. A local stop is
not a broker-held stop: gaps, stale/disconnected market data, rejected
orders, and market halts can result in a worse exit or an unclosed
position. Validate the strategy and operating procedures before any live
use; tests do not constitute production approval.

## Confirmation timeframes and diagnostics persistence

Configured confirmation timeframes default to 15m, 30m, 60m, 4h, and daily.
The 4h candles are resampled from hourly history because Kite has no native
240-minute historical interval. Higher-timeframe candles align to the NSE
09:15 IST open; missing history is omitted rather than fabricated. Only F2
(higher-timeframe confirmation) reads a confirmation timeframe (60m by
default, or daily if `SCORING_HTF_CONFIRMATION_USES_DAILY` is set), using
only a strictly earlier IST session's completed daily candle when that's
the configured reference.

The `Persist every scoring evaluation` setting defaults off; every
evaluation (signal or no-signal) is still logged. Enabling it stores every
evaluation's full diagnostic snapshot (regime state, trigger results,
filter results) in the Signals page audit table after the trading process
restarts.

Completed 5-minute and higher candles are persisted for configured
signal/gate instruments to support dashboard inspection and signal audits.
One-minute candles remain in memory only. Duplicate candle inserts use one
`ON CONFLICT DO NOTHING` statement. Option contracts subscribed only for
open-order/position quotes still feed stop/target checks and pending-fill
refreshes, but do not generate unused candles. Raw ticks are not persisted.

A background OHLC-reconciliation thread in `MarketDataService` runs
every `RECONCILIATION_DELAY_SECONDS` (default 20 s) and fetches the
exchange-authoritative OHLC for each recently completed candle from
Kite's historical API, overwriting the tick-aggregated value when it
differs. This corrects rounding and aggregation drift so displayed candles
match Kite's own chart; it runs independently of the signal path and never
delays strategy evaluation or order placement.

### Database retention and maintenance

After startup instrument synchronization, the algorithm removes candles for
tokens that are neither current watchlist tokens nor active `technical_scoring`
options gate futures. It then applies batched retention:

| Data | Retention |
| --- | --- |
| 1-minute and other sub-5-minute candles | Not retained |
| 5- to 29-minute candles | 60 days |
| 30- to 1,439-minute candles | 180 days |
| Daily candles | 730 days |
| Strategy diagnostics | 30 days |
| Consistent or reconciled runs with no detail records | 30 days |

Live signals, orders, positions, trades, and execution attempts are not
deleted. Cleanup runs in transactions of 5,000 rows. If both watchlists are
empty, stale-token cleanup is skipped so historical candles are not removed
accidentally. A maintenance failure is logged and does not block startup.

Schedule the post-close command at 16:00 IST on trading days:

```powershell
C:\Victor\GROWW\trading_platform\.venv\Scripts\python.exe scripts\db_maintenance.py
```

Set Task Scheduler's **Start in** directory to
`C:\Victor\GROWW\trading_platform`. Backtests use an isolated temporary
database and fetch history from Kite, so production retention does not
limit their date range. Do not run `VACUUM FULL` on production; autovacuum
reclaims deleted rows without long exclusive locks.

`technical_scoring` calculates classic pivots once from the previous
completed 1440-minute session candle. It records `P`, `BC`/`TC`, `R1`-`R3`,
`S1`-`S3`, CPR bounds/width, and the source session date in the signal
snapshot for diagnostics, and uses the CPR bounds to decide whether a gap
is significant enough for T2 (gap resolution) to treat it as a genuine
gap versus noise. Displayed pivot/CPR levels are rounded to two decimal
places; calculations retain full Decimal precision. If prior daily history
is unavailable or invalid, the feature is omitted. Backtests use only
daily candles from earlier IST session dates; the same-day daily bar is
never used to create that day's pivot levels.

F1 (flow) requires directional OI buildup or a qualifying volume spike as
confirmation; every evaluation's regime state, trigger results, and filter
results persist to the diagnostics table by default.

In OPTIONS mode, F1's OI/volume check and T3's OI-buildup confirmation use
a synchronized, unexpired FUT contract, because index candles do not
provide OI and may have no usable volume. Its OI and volume supply only
flow confirmation; the index remains the pattern/trigger source and the
signal source. Live and paper entries wait for a matching futures candle,
and missing or misaligned reference data fails closed. Sync NFO futures
before starting the OPTIONS runtime or a backtest; the backtest fails
validation if no contract covers the full run.
For live protective monitoring, broker positions are refreshed during the
recovery cycle rather than fetched on every tick. If that snapshot is older
than 30 seconds, the runtime withholds protective action until it can refresh
broker exposure; check reconciliation and broker connectivity before
resuming.

## Running with Docker

```powershell
docker build -t algo-trading .
docker run --rm --env-file .env algo-trading
```

The Dockerfile installs `requirements.txt`, then installs
the package itself (`pip install -e .`). `APP_MODE` defaults to
paper in PostgreSQL; the mode (`paper` or `live` — no "backtest" startup
mode) is changed through the protected dashboard. The process stays up
and waits whenever NSE is closed rather than exiting.
Live order submission additionally requires the independently trusted
`ORDER_EXECUTION_ENABLED=true`, `APP_ENV=production`, and valid Kite
credentials. The default container command runs only
`python -m trading_system.main`. Run the dashboard in a separate container
with `docker run --rm --env-file .env -e DASHBOARD_HOST=0.0.0.0 -p 8000:8000
algo-trading python -m dashboard.main`. PostgreSQL/Redis are expected to
run as separate services (e.g. via `docker-compose` or managed instances) --
point `POSTGRES_HOST`/`REDIS_HOST` at them via the env file.

## PostgreSQL setup

Any local PostgreSQL 13+ works. The quickest option is Docker:

```powershell
docker run --name algotrading-postgres -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=algotrading `
  -p 5432:5432 -d postgres:16
```

Then point the application at it via `.env` (defaults already match the
command above):

```
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DATABASE=algotrading
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
```

Verify connectivity and apply the schema:

```powershell
python scripts/health_check.py   # optional: confirms PostgreSQL is reachable
alembic upgrade head             # apply the complete database schema
```

`Settings.postgres_dsn` builds the connection string from these
variables (`postgresql+psycopg2://user:password@host:port/database`);
nothing needs to be configured separately for Alembic or the
application -- both read the same `Settings`.

## Database migrations

Schema is managed with Alembic (never create tables manually or via
`Base.metadata.create_all()`):

```powershell
alembic upgrade head           # apply all migrations
alembic revision --autogenerate -m "message"  # generate a migration from model changes
alembic downgrade -1           # roll back the last migration
```

Migrations `0023` and `0024` add durable live trailing-exit state and its
timestamped change history to `positions`. Apply `alembic upgrade head`
before deploying this version; without them, live trailing-state updates
cannot be persisted and the runtime will not arm a new trail.

Migration `0025` applies incremental schema changes (see migration file for
details). Migration `0026` seeds default values for all 93 `dashboard_settings`
keys using `INSERT ... ON CONFLICT DO NOTHING`, so existing saved settings are
never overwritten. It covers all setting groups: trading, equity swing, risk
limits, circuit breaker, idea clustering, entry/exit, scoring, and audit flags.
Run `alembic upgrade head` before starting this version to ensure all keys have
defaults visible in the **Trading & risk settings** dashboard page.

`alembic.ini` and `migrations/env.py` read the database URL from
`Settings.postgres_dsn` so no separate DB URL configuration is needed.
`migrations/env.py` sets `target_metadata = Base.metadata` (imported from
`trading_system.storage.db.base`, which imports
`trading_system.storage.db.models` for its side effect of registering
every ORM class), so `--autogenerate` reflects future model changes.

The initial migration (`migrations/versions/0001_initial_schema.py`)
creates five tables -- `instruments`, `signals`, `orders`, `positions`,
`trades` -- with the same indexes, foreign keys, unique/check
constraints, and native PostgreSQL enum types as the ORM models in
`trading_system/storage/db/models.py`. Raw high-frequency ticks are
intentionally **not** persisted to PostgreSQL.

Migration `0012` updates the instrument lot-size check to allow zero only
for `INDICES` reference rows; tradable instruments still require a positive
lot size. Migration `0011` adds dashboard score, settings, and audit tables.
Migration `0015` adds paper-session runtime state; `0016` idempotently seeds
the options/equity profile settings while preserving existing values; `0017`
creates the NSE CM/FO holiday cache.

## Redis setup

Any local Redis 6+ works. The quickest option is Docker:

```powershell
docker run --name algotrading-redis -p 6379:6379 -d redis:7
```

Then point the application at it via `.env`:

```
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_SSL=false
REDIS_SOCKET_TIMEOUT=5
REDIS_CONNECT_TIMEOUT=5
```

`Settings` (`config/settings.py`) reads these the same way it reads the
PostgreSQL variables; nothing needs separate configuration wiring.

Verify connectivity:

```powershell
python scripts/health_check.py   # reports postgres/redis/broker health, exits 1 on any failure
```

or from a Python shell:

```python
from config.settings import get_settings
from trading_system.storage.redis import RedisClient

settings = get_settings()
client = RedisClient(
    host=settings.redis_host, port=settings.redis_port, password=settings.redis_password,
    db=settings.redis_db, ssl=settings.redis_ssl,
)
print(client.health_check())  # True if Redis is reachable
```

`Application.health()` also reports `redis: true/false` once the app is
running (see [Running the algorithm](#running-the-algorithm)).

## Redis responsibilities

| | PostgreSQL | Redis |
| --- | --- | --- |
| Role | Durable source of truth | Fast, non-durable runtime state |
| Stores | instruments, orders, positions, trades, signals, historical records | latest market snapshots, strategy runtime state, a fast position-state cache, distributed locks, dedup, generic cache, cached option chains |
| Survives a restart | Yes, always | Only if TTL/eviction hasn't cleared it -- never relied upon |
| Managed by | Alembic migrations | `RedisKeyBuilder` + the Phase 3 stores (no schema/DDL) |

```
             ┌──────────────┐
             │ PostgreSQL   │
             │ Durable      │
             └──────┬───────┘
                    │
             ┌──────▼───────┐
             │ Trading App  │
             └──────┬───────┘
                    │
             ┌──────▼───────┐
             │ Redis        │
             │ Fast State   │
             └──────────────┘
```

Redis must never become the sole source of truth for durable business
state -- it exists purely so hot-path code (strategy/risk/order logic)
can avoid a PostgreSQL round trip for data that changes far more often
than it needs to be durably persisted.

## Redis key naming

Every Redis key is built by `trading_system.storage.redis.keys.RedisKeyBuilder`
-- no other module constructs a raw key string. Convention:

```
trading:{environment}:{kind}:{id}
```

| Kind | Example | Used by |
| --- | --- | --- |
| `market` | `trading:development:market:256265` | `MarketStateStore` (latest tick/OHLC/OI snapshot) |
| `tick` | `trading:development:tick:256265` | reserved for future raw-tick storage |
| `position` | `trading:development:position:256265` | `PositionStateStore` |
| `strategy` | `trading:development:strategy:placeholder` | `StrategyStateStore` |
| `lock` | `trading:development:lock:order-exec` | `DistributedLock` |
| `dedup` | `trading:development:dedup:<signal-id>` | `DeduplicationStore` |
| `cache` | `trading:development:cache:instrument:256265` | `CacheStore` |
| `option_chain` | `trading:development:option_chain:NIFTY:2024-12-26` | `OptionChainCacheStore` (Phase 5) |

`{environment}` is `Settings.app_env` (`development`/`paper`/`production`,
etc.), so different environments sharing one Redis instance can never
collide on the same key.

## Redis locks

`trading_system.storage.redis.lock.DistributedLock` exists to prevent
duplicate/concurrent execution of the same logical operation (e.g. two
processes both trying to act on the same signal):

```
Strategy generates signal -> acquire_lock(name, ttl) -> check state
    -> create order -> release_lock(name)
```

- **Acquisition** uses atomic `SET key value NX EX ttl` -- never a
  `GET`-then-`SET` race.
- **Release** uses a per-holder token checked inside a `WATCH`/`MULTI`
  transaction, so a lock can never be released by a holder that doesn't
  currently own it (e.g. after its TTL already expired and someone else
  acquired it).
- **TTL-bounded**: a crashed process can never hold the lock forever.

## Utility scripts

```powershell
python scripts/health_check.py                 # verify Postgres/Redis/Kite connectivity
python scripts/download_instruments.py          # sync both NFO and NSE
python scripts/download_instruments.py NSE      # sync one exchange
python scripts/download_instruments.py NSE NFO  # sync selected exchanges
```

`health_check.py` is suitable for use as a container/orchestrator
readiness probe. `download_instruments.py` upserts instruments into the
`instruments` table via `InstrumentSyncService` -- safe to run
repeatedly, existing rows are updated in place rather than duplicated.
After a valid, nonempty exchange snapshot is downloaded, instruments no
longer present are deleted unless referenced by trading or reconciliation
records. Cleanup is scoped to that exchange and committed atomically with
the updates. Empty or invalid snapshots skip deletion. Logs include
`instruments_removed` and `instruments_retained_for_history`; sync never
deletes the linked trading history.
NSE sync includes `NIFTY 50` and `NIFTY BANK` index references; these have
zero lot/tick sizes and are for dashboard inspection, not order placement.

## Kite market-data WebSocket

Paper and live runtimes wait for the initial Kite WebSocket handshake before
reporting the runtime as started. The client negotiates TLS 1.2 with Kite's
WebSocket endpoint. If startup reports a WebSocket error, check the structured
`KITE_ERROR` and `KITE_WS_DISCONNECTED` logs, confirm the daily Kite access
token is current, and verify outbound connectivity to `ws.kite.trade:443`.
This check does not place orders.

## Logging

`configure_logging()` (`utils/logger.py`) installs one consistent setup
for the whole application -- no module configures its own logging.
Records go to two places:

- **stdout**, as single-line JSON via `JsonFormatter` (ships directly to
  CloudWatch Logs or any JSON-aware log pipeline).
- **`logs/trading_system.log`**, the same JSON format, via a
  `RotatingFileHandler` (5 MB per file, 5 backups kept) so logs never
  grow unbounded. Generated log files are `.gitignore`d.

Example record:

```json
{"timestamp": "2026-08-11T09:15:00+00:00", "level": "INFO", "component": "trading_system.application", "event": "Trading mode: PAPER", "app_env": "development"}
```

Every record includes `timestamp`, `level`, `component` (logger name via
`logging.getLogger(__name__)`), and `event` (the log message), plus any
extra structured fields (e.g. `instrument`, `order_id`, `signal`).
Canonical event codes for major lifecycle/trading events live in
`utils/logger.py::Event` (`APPLICATION_STARTED`, `BROKER_CONNECTED`,
`ORDER_FILLED`, `RISK_LIMIT_TRIGGERED`, etc.).

**Sensitive values are never logged.** As defense in depth, `JsonFormatter`
also redacts any extra field whose key matches a known secret name
(`kite_api_key`, `kite_api_secret`, `kite_access_token`,
`postgres_password`, `redis_password`, `aws_access_key_id`,
`aws_secret_access_key`) to `***REDACTED***`, even if a future change
accidentally passes one through `extra=`.

Set `LOG_LEVEL=DEBUG` in `.env` for verbose logs (respected by both the
console and file handlers).
