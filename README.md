# stocks-signals

A small research tool I built to track a handful of big tech stocks and tell me when one looks cheap or expensive compared to its own history.

It looks at three things for each stock:

- **Earnings**: what analysts expect the company to earn over the next four quarters
- **Valuation**: the stock's forward P/E compared to its own past range, plus forward PEG so fast growers aren't unfairly flagged as expensive
- **Momentum**: winning streaks, RSI, and moving averages as extra context

When a stock trades near the bottom of its usual range while earnings are rising, it flags a buy. Near the top of the range, it flags a trim.

Watchlist right now: NVDA, MSFT, AAPL, GOOGL, AMZN, META, TSLA, AMD, AVGO, MU.

## How it works

Every day a job pulls forward earnings estimates (FMP), prices (yfinance), and reported earnings (SEC EDGAR), then saves a snapshot to a SQLite database.

The main thing I cared about was not fooling myself in backtests. If you overwrite yesterday's estimates with today's, your history quietly turns into hindsight. So the estimate tables are append only. The database itself blocks updates and deletes on them, and every row keeps the date it was recorded. The downside is that history starts thin and builds up over time, since free data sources only give today's estimates.

A few other details:

- The "next four quarters" window follows each company's own fiscal calendar (NVDA's year ends in January, Apple's in September), not calendar quarters
- Bad data (negative prices, sudden unexplained jumps, currency mismatches) gets quarantined and logged instead of saved
- When a company reports, the actual result is compared to the estimate from the day before, so I can see how accurate each source is

## Status

Done:
- Data pipeline and daily refresh job (runs on a Raspberry Pi)
- Valuation engine: P/E range, buy/trim signals, forward PEG

Still to do:
- Charts and a Streamlit dashboard
- Backtesting the signals

## Setup

Needs Python 3.11+.

```bash
make install
cp .env.example .env     # add your FMP key and an email for the SEC user agent
make init-db
make test
```

Check the data sources are working, then run the daily job:

```bash
python scripts/validate_live.py
python scripts/daily_refresh.py
```

## Tests

There are around 100 tests covering the fiscal calendars, the four quarter window, the data quality checks, and the data source parsers. Linting and type checks use ruff and mypy.

This is a personal project, not investment advice.
