# How-To Guide

This page is a practical, step-by-step guide to actually *using* the
trading system — running a backtest, running it against live market data
in safe paper mode, changing settings, and the handful of everyday tasks
around those. It's written for someone operating the system day to day,
not for someone reading the source code.

If you haven't installed/configured the project yet, do that first: see
[Setup & Configuration](setup.md). If you want to understand *how* the
system makes a decision before you start changing things, read
[Flow & Worked Examples](flow-and-examples.md) — it walks through a full
example trade with real numbers.

Every command below is run from the project folder (`trading_platform`)
with your virtual environment activated:

```powershell
cd trading_platform
.\.venv\Scripts\Activate.ps1
```

## Before you start: two one-time steps

**1. Check that everything is connected.**

```powershell
python scripts/health_check.py
```

This tells you whether the database, the cache, and your broker
connection are all working. Fix any failures here before doing anything
else — nothing downstream will work reliably otherwise.

**2. Load the instrument master.**

The system needs broker metadata for contracts and NSE index references.
Download the instrument master once and refresh it occasionally as new
contracts are listed:

```powershell
python scripts/download_instruments.py
```

With no arguments, the script syncs both `NFO` (futures/options) and
`NSE` (cash-market instruments and index references). You can request one
exchange or both explicitly:

```powershell
python scripts/download_instruments.py NSE
python scripts/download_instruments.py NFO
python scripts/download_instruments.py NSE NFO
```

Sync updates by instrument token and removes instruments absent from the
latest valid, nonempty Kite snapshot for that exchange. Obsolete instruments
referenced by signals, orders, positions, trades, trade intents, or
reconciliation records are retained to preserve history; those records are
never deleted by sync. Empty or partly invalid downloads skip pruning, and
database failures roll back both updates and deletions. Completion logs show
removed and history-linked retained counts.

The main trading application, paper-trading start command, and backtest
command also refresh **both NSE and NFO at every process start** before
trading or historical-data work proceeds. A Kite download or database
sync failure aborts that process; inspect the exchange-specific error and
restore connectivity before retrying. The dashboard server is read-only
with respect to instrument sync and does not trigger this startup refresh.
The manual command remains useful for seeding the instrument table before
a token-watchlist migration or dashboard configuration.

> **Index references:** the NSE dump includes `NIFTY 50` and `NIFTY BANK`
> (the BANKNIFTY index). They are stored for inspection, with Kite's
> `INDICES` segment and zero lot/tick sizes; they are not directly tradable.
> For an options-watchlist underlying, use the index reference as the signal
> instrument and let the system select/trade its CE/PE. Equity-watchlist entries
> must be tradable cash equities; an index cannot be directly ordered. In the dashboard, search for
> `NIFTY BANK` rather than `BANKNIFTY`, which is the familiar name but not
> Kite's index-master symbol.

The watchlist picker stores the selected underlying instrument token (not
the displayed name), so search and select the synchronized EQ row after
instrument sync. Existing databases with symbol-based watchlists must run
`python scripts/migrate_watchlists_to_tokens.py` and review the dry-run
before `--apply` and before starting the token-based application version.
For example, NIFTY 50 is the NSE `INDICES` instrument with token `256265`;
the stored JSON value is the numeric array `[256265]`, not `["NIFTY 50"]`
or `["256265"]`. Keep `EQUITY_WATCHLIST` as `[]` unless adding tradable
cash equities. Prefer the migration command over a direct SQL update so
the conversion is validated and recorded in the settings audit table.
NIFTY BANK is token `260105`, so selecting both indices gives
`OPTIONS_WATCHLIST=[256265,260105]`.

Options-watchlist positions use the intraday CE/PE profile and are
scheduled to square off at 15:00 IST by default. Equity-watchlist positions
use a long-only swing profile: daily candles, CNC delivery, a 2x ATR stop
(5% fallback if history is insufficient), and a 2R target. An equity SELL
signal closes an existing long and cannot open a short. These profile
values can be changed in Trading & risk settings. Stops are monitored by
the application, not held at the broker; an overnight price gap or market-
data interruption can exceed the configured stop.

Configured paper mode runs all selected instruments in one session with one
shared capital pool and risk budget. Each instrument keeps its own strategy
engine. Older per-instrument sessions with open positions or pending orders
must be reconciled before the runtime can consolidate them. Confirmation
timeframes default to 15, 30, 60, 240, and 1440 minutes; 4h history is built
from hourly bars because Kite does not provide a native 240-minute interval.

## How to view the dashboard

Before running a backtest or paper session blind, it's worth knowing you
can *see* the data directly in a browser instead of reading raw log
lines or querying the database by hand:

```powershell
python -m dashboard.main
```

This starts only the dashboard/API. Open `http://127.0.0.1:8000/` (or the
configured dashboard host/port) in any browser. Start the algorithm
separately with `python -m trading_system.main`. Both processes read the
same PostgreSQL settings. The dashboard reads trading records and has
a protected editor for allow-listed runtime, risk, watchlist, and scoring
settings. Use the shared sidebar to open independent, bookmarkable pages:

Use **Export Excel** in the toolbar to download all non-empty tables on the
current page as a multi-sheet `.xlsx` workbook. It includes rows already
loaded in the page; limited or paginated tables do not fetch extra records.
On an individual backtest detail page, export instead fetches the complete
run detail and writes separate sheets for summary metrics, configuration,
scoring diagnostics, signal/order audit, trades, data-quality warnings, and
errors. Nested component, risk-check, and trailing-exit details are retained
in the exported cells even when their page rows are collapsed.

- **Dashboard** (`/`) — filled trades, open positions, realized and unrealized
  P/L, win ratio, failed/pending orders, and activity counts. Available
  account cash is fetched live from Kite and shown as unavailable if the
  broker balance cannot be retrieved.
- **Metrics** (`/metrics`) — activity and realized P/L for a selected date
  range, with a separate daily breakdown for the To date and a current account
  snapshot. The initial range is the first day of the current month through
  today. Historical open position P/L is not reconstructed; unrealized P/L is
  shown in the current account snapshot.
- **Market holidays** (`/holidays`) — the cached NSE trading-holiday list,
  with dates, CM/FO segments, descriptions, and sync timestamps.
- **Score history** (`/scores`) — normalized score snapshots stored separately from signals
  and trades, including instrument symbols and scoring matches.
- **Score settings** (`/score-settings`) — scoring thresholds and
  individual pattern/indicator weights, including the daily pivot-context weight.
- **Instruments & watchlists** (`/instruments`) — search synchronized
  instrument records and add/remove token-based options/equity watchlist
  entries. Options watchlists analyze the underlying EQ/index and trade
  the selected CE/PE; equity watchlists analyze and trade the same cash EQ.
  For each watchlist, search for an instrument, select it from the results,
  and use its Add button. Remove entries from the selected-watchlist list at
  the bottom of the page. These are pending edits until you enter the
  dashboard admin token and select **Save watchlists**.
- **Backtests** (`/backtests`) — enter the dashboard admin token and select
  **Run saved configuration** to queue a run from the saved backtest settings.
  The run starts in the dashboard service without restarting or stopping the
  paper/live trading runtime; the list refreshes while it is queued or running.
  Only one backtest can run at a time. The newest run is selected automatically;
  choose a different run in the list below its audit to inspect that run.
  Inspect run metrics and each completed
  trade. Run details include equity, gross/net P&L, win/loss counts,
  drawdown, holding time, Sharpe/Sortino, streaks, costs, exposure, and
  rejected signals. The audit table expands score components into separate
  timeframe, direction, contribution, strength, weight, multiplier, and
  detail columns; every risk check has its own status and reason columns.
  Run setup also records scoring weights/thresholds/gates, the effective
  risk policy, and execution assumptions. The scoring near-miss section
  shows macro/flow gate outcomes and reasons, pivot context, and every
  component value. OPTIONS fills use the next bar's open with 0.75%
  adverse premium slippage; EQUITY fills retain zero slippage by default.
  The completed-trades table includes each trade's final signal score for
  comparison with its realized result.
  With the dashboard admin token, delete a terminal run to remove its
  summary, trades, and local audit database; pending/running runs cannot be deleted.
- **Trading & risk settings** (`/risk-settings`) — application mode,
  strategy, paper/backtest parameters, risk limits, trading hours, and
  stop-loss/target parameters.
- **Paper sessions** (`/paper-sessions`) — the session list supports
  **multi-select checkboxes** in the first column. After selecting one or
  more sessions, two toolbar buttons become active:
  - **Export selected** — downloads a full multi-sheet XLSX for a single
    session, or a ZIP of one XLSX per session when multiple are selected.
    Each XLSX contains: Session Summary (metrics + key fields), Configuration
    (every config key/value), Trades, Open Positions, Pending Orders, Equity
    Curve, Scoring Diagnostics, and Signal & Order Audit. This is a complete
    snapshot — not the minimal generic table export.
  - **Delete selected** — bulk-deletes all eligible selected sessions (each
    must be stopped/errored, with no open positions or pending orders). Sessions
    that cannot be deleted are listed with a reason; eligible ones are deleted
    regardless.
  Click a row to open the detail view: cash/equity, gross/net and unrealized
  P/L, costs, win/loss statistics, drawdown, holding time, Sharpe/Sortino,
  streaks, exposure, rejected entries, open positions, pending orders, completed
  trades with final signal scores, equity history, score diagnostics, and
  signal/risk/order audit. The detail toolbar also has an **Export full
  session** button (same complete XLSX as above, for that session only).
  New sessions save snapshots after processed candles and fills; the detail
  view refreshes every 30 seconds. Ratios without sufficient observations are
  unavailable, not zero. Older sessions may lack detailed snapshots or
  session-linked audit records. Shared trading audit records are retained;
  deleting a session is not an exit or stop-trading command.
- **Operational pages** — Signals, Orders, Positions, Trades, Risk
  Decisions, Trade Intents, Reconciliation, and Candles
  each have their own page and refresh action.

Signals show compact fields with an expandable human-readable detail panel;
the scoring evaluation audit appears below. Near-miss components with zero
contribution are omitted. `STRATEGY_EVALUATION_LOGGING_ENABLED` defaults to
false; enable **Persist every scoring evaluation** in Trading & risk settings
to store all scoring attempts, then restart the algorithm. This increases
database write and storage volume.

Orders and Signals offer an admin-token-protected Delete action only for
eligible unlinked records. Filled orders, algorithm-linked orders, paper-
session signals, and signals with score/risk/trade history are retained. The
API displays the reason when a record cannot be deleted; deleting a row never
acts as a position exit.

Every displayed date/time is explicitly formatted in **IST
(`Asia/Kolkata`)**, regardless of the browser or computer timezone.

To enable editing, configure `DASHBOARD_ADMIN_TOKEN` in AWS Secrets
Manager and restart the application. Enter that token on the
Instruments & watchlists page to save watchlists; enter it on the relevant
settings page to save risk or scoring settings. Keep it secret: it
authorizes changes to trading risk and scoring configuration. Editing
remains disabled when the token is empty. Apply the database migrations
first with `alembic upgrade head`; migrations `0011`-`0013` add dashboard
settings and normalize runtime configuration, `0015` persists paper swing
positions across restarts, and `0016` seeds the options/equity profile
defaults without replacing existing DB values. `0017` caches NSE holidays,
`0018` stores near-miss diagnostics, and `0019` updates only scoring weights
that still match the old shipped defaults. `0020` applies the requested
scoring weights to saved dashboard settings and records each change in the
settings audit table without changing score thresholds. `0026` seeds default
values for all 93 editable keys across eight groups — Trading, Equity swing,
Risk limits, Circuit breaker, Idea clustering, Entry/exit, Scoring, and Audit
— using `ON CONFLICT DO NOTHING`, so it never overwrites saved values.

**Trading & risk settings** covers eight groups: *Trading* (mode, strategy,
paper/backtest parameters), *Equity swing* (candle interval, ATR stop multiplier
and fallback percentage, target ratio, execution product), *Risk limits* (per-trade
risk, daily loss, positions, trades, exposure, quantity, premium exposure, data
staleness limit, stop-loss points/interval), *Stop-loss & target* (method, ATR
period/multiplier, percentage, target ratio), *Circuit breaker*, *Idea clustering*
(cluster window, max entries per idea, legacy pyramiding toggle), *Entry/exit*
(trailing exits, partial exit, time stop), and *Scoring* (regime thresholds,
trigger enables, aging parameters, time windows). All values are stored in
PostgreSQL and loaded at algorithm startup; in-flight trading is not affected
until restart.

When saving an options watchlist, the API requires the synchronized
instrument master to contain both CE and PE contracts for at least one
shared expiry that satisfies the configured minimum days to expiry. The
call and put must have the **same expiry**. A `422 Unprocessable Content`
response with a message about missing synchronized CE/PE contracts means
this check did not pass in the database used by the running dashboard.
Refresh/synchronize NSE and NFO instrument data with
`python scripts/download_instruments.py`, check that both option types
exist for a common eligible expiry, and retry. A rejected save does not
change the saved settings. After installing a backend code update, restart
the dashboard process before retrying; an already-running server continues
to use the code loaded when it started.

`/api/runtime` reports that the runtime is managed separately. Inspect
Backtests, Paper Sessions, and algorithm logs for run outcomes. An invalid
persisted configuration prevents the algorithm from starting while the
dashboard remains available for correction. The three health indicators
show whether PostgreSQL, Redis,
and your Kite connection are currently healthy (the same check as
`scripts/health_check.py`) and refresh automatically every 20 seconds.

Stop each process with `Ctrl+C`. `scripts/run_dashboard.py` is a
compatibility shim for `python -m dashboard.main`. The detached dashboard
does not submit orders; manual position exits are unavailable from it.

## How to run a backtest

A backtest replays **past** price data through the exact same
strategy/risk/order logic the live system uses, so you can see how a
strategy would have performed — without risking any real money and
without needing the market to be open.

### Step 1 — find the instrument token to test

Every instrument has a numeric token the system uses internally. In options
mode, use the synchronized cash/index row as the signal source; trade sizing
uses the selected option's own lot size. To inspect the NIFTY 50 index row:

```powershell
python -c "from sqlalchemy import select; from config.settings import get_settings; from trading_system.storage.postgres import PostgresClient; from trading_system.storage.db.models import Instrument; s=get_settings(); pc=PostgresClient(s.postgres_dsn); session=pc.session().__enter__(); r=session.scalar(select(Instrument).where(Instrument.segment == 'INDICES', Instrument.tradingsymbol == 'NIFTY 50')); print(r.instrument_token, r.tradingsymbol, r.exchange, r.segment, r.instrument_type.value, r.lot_size, r.tick_size)"
```

Verify the token against the synchronized database:

| What you want to test | Token | Symbol | Exchange/Segment | Lot size |
| --- | --- | --- | --- | --- |
| NIFTY 50 index signal source | `256265` | `NIFTY 50` | `NSE` / `INDICES` | `0` in the instrument master |
| NIFTY BANK index signal source | `260105` | `NIFTY BANK` | `NSE` / `INDICES` | `0` in the instrument master |
| NIFTY near-month futures | *(changes monthly; not an index signal source)* | `NIFTYxxFUT` | `NFO` / `NFO-FUT` | varies |

### Step 2 — configure and run the backtest

On **Trading & risk settings** (`/risk-settings`), choose the strategy,
instrument mode, candle interval, and initial capital. Add the underlying
instrument token(s) to the matching options or
equity watchlist on **Instruments & watchlists** and save. Backtests no
longer have their own dates on the settings page — they're entered
per-run, directly on the **Backtests** tab. Make sure `python -m
dashboard.main` (and, if you want paper/live running at the same time,
`python -m trading_system.main`) are running, then:

1. Open **Backtests** (`/backtests`) and enter the dashboard admin token.
2. Pick a start and end date in the calendar (presets: last 5 days, last
   30 days, current month — it shows an approximate trading-day count and
   refuses future dates or a reversed range).
3. Click **Run Backtest**. The run is queued in the dashboard process
   itself — it needs no restart of, and has zero effect on, any running
   paper/live trading. Only one backtest can run at a time.
4. Watch the status chip, progress bar, current candle timestamp, and
   elapsed time update as it runs (polled automatically).
5. Click **Stop Backtest** at any point to request a smooth stop — it
   finishes the current candle, force-closes any open simulated
   positions, and still produces a fully exportable `STOPPED` result
   (confirm via the dialog; this cannot be undone mid-run, but the result
   stays available afterward).
6. When it finishes (`COMPLETED` or `STOPPED`), the results panel loads
   automatically. Use **Export** on the run's detail page to download an
   XLSX (or CSV zip) with every sheet described in
   [Flow, Strategy Logic & Diagrams, section 6](flow-and-examples.md#6-worked-example-running-a-backtest-from-the-dashboard).

A backtest requires at least one synchronized token in the selected
watchlist; the end date is inclusive. The old `scripts/backtest.py` path
is only a compatibility shim; it accepts no backtest arguments.

### Backtest troubleshooting

| What you see | What it means | What to do |
| --- | --- | --- |
| `422` when clicking Run | The date range is invalid (future date, end before start, or missing). | Fix the dates in the calendar; the page validates before submitting. |
| `409` when clicking Run | A backtest is already queued or running. | Wait for it to finish, or Stop it first — only one runs at a time. |
| `INSUFFICIENT_CAPITAL` rejections | The selected option/equity position exceeds configured risk or exposure limits. | Review the contract and persisted risk checks in the Signals & Risk Audit export sheet before changing limits. |
| `OUTSIDE_TRADING_WINDOW` on a signal | Intraday backtests evaluate configured windows and first/last-session guards at the simulated candle-close time in IST. Daily equity swing backtests do not apply intraday-only windows. | Check the saved window/edge settings and inspect the signal timestamp and risk reason in the export. |
| Zero trades despite signal activity | Option contract/premium candles may be unavailable, the regime/filters may be blocking every candidate, or risk checks may reject signals. | Inspect the Candle Log and Rejected and Blocked export sheets for the exact reason on every candle. |
| `status: FAILED` | Something broke — most commonly, the database schema isn't up to date. | Run `alembic upgrade head` (see "How to update the database" below), then try again. |

## How to run paper trading

Paper trading watches real-time market data while simulating orders and
fills. Configure `APP_MODE=paper`, the strategy, candle interval,
and one or more synchronized underlying instruments in the dashboard,
save, then start the algorithm process:

```powershell
python -m trading_system.main
```

Paper sessions and runtime records are visible in the separately running
dashboard. Each start creates a new paper-session ID and fresh performance
metrics; prior sessions remain available in session history. On restart,
confirmed open paper positions are carried into the new session, pending
simulated orders are cancelled, and performance metrics are reset. Recovery
requires a current price for every carried position; inconsistent or
unresolved order state blocks startup for manual review. A renewable runtime
lease prevents a second process from trading the same configured watchlist.
The Overview and Metrics pages show the latest paper session separately from
broker-account totals. No real orders are placed in paper mode. The old
`scripts/paper_trade.py` path is only a compatibility shim and accepts no
session arguments.

## How to go live (placing real orders) — read this first

**Live trading is turned off by default, on purpose, and in three
separate places at once.** All three must be explicitly set for a real
order to ever reach your broker:

1. Select `APP_MODE=live` in the dashboard.
2. Configure `APP_ENV=production` outside the database.
3. Set `ORDER_EXECUTION_ENABLED=true` in the trusted environment/secrets
   configuration; it is never dashboard-editable.

This is deliberate: the system assumes paper trading unless you
*unambiguously* say otherwise. Before touching any of these:

- Run your strategy in paper mode for a meaningful stretch of time first
  and review the results honestly — see
  [Safety Mechanisms & Roadmap](safety-and-limitations.md) for exactly
  what hasn't been independently validated yet for either built-in
  strategy.
- Make sure your risk settings (below) reflect money you are actually
  willing to lose — they are the only thing standing between a strategy
  decision and a real order. The stop-loss/target/trailing/partial-exit/
  time-stop exit mechanics do run automatically once a position is open
  (see [Flow, Strategy Logic & Diagrams](flow-and-examples.md)), but they
  depend on a live tick feed — see the safety page's known gaps for what
  that does and doesn't cover.

With live mode selected but the trusted execution gate disabled, the
runtime is monitor-only and does not submit orders. Startup reconciliation
checks existing broker orders and positions before live entries resume. If
the broker state is unresolved, the runtime continues monitoring but keeps
new entries disabled until the mismatch is resolved. With all independent
gates enabled and reconciliation clear, the configured strategy and
watchlists run through the live risk/reconciliation pipeline. Launch only
with an explicit understanding of the remaining limitations and operational
risks.

## How to change settings

Configuration has distinct owners. AWS Secrets Manager
(`victor/zerodha/kite`) supplies the allow-listed broker/Git credentials,
PostgreSQL/Redis connection values, and dashboard admin token.
PostgreSQL dashboard settings supply application mode, strategy,
watchlists, paper/backtest parameters, risk controls, and scoring
weights/thresholds; saved rows override
corresponding local settings when present. `.env` supplies bootstrap and
local/runtime values such as AWS region/secret name, app environment,
and log level.

Dashboard edits are validated and audited in PostgreSQL. Restart the
trading process for them to take effect; settings are not hot-reloaded.
The dashboard admin token comes from AWS Secrets Manager and is not
stored in PostgreSQL.

When you lower **Target reward ratio** below the saved **Minimum
risk/reward** in Trading & risk settings, the dashboard lowers the minimum
to the same value in that save. This keeps the target from being rejected
by a higher minimum; to retain a higher minimum, keep the target at least
as high as that minimum.

### Settings you'll most commonly want to change

| What you want to do | Setting name | Example value |
| --- | --- | --- |
| Limit how much you can lose on one trade | `RISK_MAX_RISK_PER_TRADE` | `1000` (rupees) |
| Limit total money committed across all open trades | `RISK_MAX_EXPOSURE` | `200000` (rupees) |
| Limit how many trades happen in a day | `RISK_MAX_DAILY_TRADES` | `10` |
| Stop trading for the day after a loss | `RISK_MAX_DAILY_LOSS` | `5000` (rupees) |
| Only trade during certain hours | `RISK_TRADING_WINDOW_START` / `RISK_TRADING_WINDOW_END` | `09:20` / `15:00` |
| Avoid the volatile first/last few minutes of the session | `RISK_AVOID_FIRST_MINUTES_OF_SESSION` / `RISK_AVOID_LAST_MINUTES_OF_SESSION` | `15` |
| Choose which indices/stocks to trade as options | `OPTIONS_WATCHLIST` | Select underlying EQ instruments in the dashboard; persisted as token IDs |
| Choose which stocks to trade directly (no options) | `EQUITY_WATCHLIST` | Select tradable cash EQ instruments in the dashboard; persisted as token IDs |
| Select paper or live runtime | `APP_MODE` | `paper` or `live` (no "backtest" startup mode — see [How to run a backtest](#how-to-run-a-backtest)) |
| Switch strategy | `STRATEGY_NAME` | `technical_scoring` or `no_op` |
| Stop trading after consecutive losses | `RISK_DAILY_CIRCUIT_BREAKER_ENABLED` / `RISK_CONSECUTIVE_LOSS_LIMIT` | `true` / `2` |
| See more detail in the logs | `LOG_LEVEL` | `DEBUG` |

The full list of every available setting, with a plain description of
each, is in [Setup & Configuration](setup.md). That page also explains
exactly how the AWS secret works if you're maintaining a shared
deployment.

> **Note on trading-hours settings and backtests:** the trading-window
> and session-edge settings above are compared against the real current
> time, because they exist to protect *live* trading. They're
> automatically ignored during a backtest (which replays a past date) so
> you don't need to change them back and forth — see the backtest
> troubleshooting table above.

## How to update the database (migrations)

The database's structure occasionally needs to catch up with the code
(e.g. a new feature needs a new table). This is a one-time step after
installing or updating the project:

```powershell
alembic upgrade head
```

It's always safe to run — it only adds what's missing and never deletes
your data. If you ever see a run fail for an unexplained reason, check
whether this step was missed:

```powershell
alembic current   # shows what your database thinks it's at
alembic heads      # shows the latest version the code expects
```

If the two don't match, run `alembic upgrade head` again.

## How to check what's happening (logs)

Everything the system does is logged as one line of structured JSON per
event, both to your screen and to `logs/trading_system.log`. A few
events worth knowing how to spot:

| Log event | What it means |
| --- | --- |
| `STRATEGY_EVALUATED` (`result: no_signal`) | The strategy looked at the latest candle and decided there was nothing worth doing — the normal, most common outcome. |
| `RISK_APPROVED` | A trade passed every risk check and is about to be sized and submitted. |
| `RISK_REJECTED` | A trade was turned down — the `reason` field says exactly why (e.g. `INSUFFICIENT_CAPITAL`, `MAX_DAILY_LOSS_EXCEEDED`, `DUPLICATE_POSITION`). |
| `ORDER_FILLED` | A (real or simulated) order was completed. |

Set `LOG_LEVEL=DEBUG` (see "How to change settings" above) if you want
far more detail while diagnosing something.

## Frequently asked questions

See the dedicated [FAQ page](faq.md) for the full list — it covers why a
strategy might not trade, what stopping a backtest does, what
`WAITING_FOR_MARKET` means, the daily circuit breaker, and more. Two
quick ones specific to this page:

**How do I stop new orders without closing open positions?**
Use the dashboard's **Pause new entries** control. It applies to paper,
live, and a running backtest. It blocks new entries, not protective exits
or already-submitted orders; it does not liquidate positions.

**How do I manually exit one or more open positions?**
Select open paper/live position lots in the dashboard and submit the manual
exit. Each selected lot receives its own audited exit with reason
`MANUAL_EXIT`. Manual exits are not available for backtest results.
