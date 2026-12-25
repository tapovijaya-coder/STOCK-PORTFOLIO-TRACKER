# Stock Portfolio Tracker

A production-ready Stock Portfolio Tracker written in Python featuring exact `Decimal` financial accounting (FIFO & Weighted Average), risk/performance analytics, portfolio rebalancing, watchlist target alerts, resilient market data caching, CSV/JSON import & export, a built-in interactive web dashboard, and a Rich CLI.

## Features

- **Exact Financial Precision**: Uses Python `Decimal` and custom SQLAlchemy `ExactDecimal` string storage everywhere — zero IEEE-754 floating-point drift or rounding dust on partial/full lot sales.
- **Chronological Accounting Engine**: Supports `BUY`, `SELL`, `DIVIDEND`, and `SPLIT` (forward & reverse) transactions. Replays chronologically so backdated entries, edits, and deletions always produce exact state and reject oversells atomically.
- **Dual Cost Basis Methods**: Switch live between **FIFO** (with full tax-lot breakdown) and **Weighted Average Cost**.
- **Risk & Performance Analytics**: Daily equity curve, annualized volatility, Sharpe ratio, max drawdown, HHI concentration score, win rate, profit factor, best/worst holdings, and sector allocation.
- **Rebalancing Engine**: Input target weights (summing to 100%) and optional fresh cash injection to generate exact BUY/SELL/HOLD trade suggestions.
- **Resilient Market Data**: Zero-extra-dependency Yahoo Finance v8 chart client (`httpx` + `tenacity` retries) with DB TTL caching, consecutive-failure circuit breaker, offline mode, and graceful stale-price fallback.
- **Production Hardening**:
  - Optional constant-time `X-API-Key` authentication (`API_KEY` env var)
  - Sliding-window per-IP rate limiting (`429` with `Retry-After`)
  - Security headers (`CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `X-Request-ID`)
  - Structured JSON logging and Prometheus `/metrics` endpoint
  - Liveness (`/health`) and DB readiness (`/ready`) probes
  - Idempotency key support on `POST /transactions`
  - CSV formula-injection protection on export and atomic dry-run validation on import
- **Zero-Build Web Dashboard**: Responsive dark/light dashboard served directly by FastAPI with zero external CDN dependencies (pure SVG charts, XSS-safe rendering).

## Quickstart

### 1. Run Locally

```powershell
# Optional: create/activate a virtual environment
pip install -e ".[dev]"

# Start the server + web dashboard
uvicorn stock_tracker.api:app --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000** for the interactive dashboard, or **http://127.0.0.1:8000/docs** for OpenAPI/Swagger docs.

Click **Load Demo** in the dashboard to immediately explore a realistic portfolio with FIFO lots, dividends, a 10-for-1 stock split, watchlist alerts, and a 45-day equity curve.

### 2. Run with Docker

```bash
cp .env.example .env
docker compose up --build -d
```

### 3. CLI Usage

```bash
stock-tracker seed-demo
stock-tracker portfolio list
stock-tracker portfolio summary 1 --method FIFO
stock-tracker tx add 1 AAPL BUY --qty 5 --price 210.50 --fees 1.00
stock-tracker price set AAPL 232.00 --prev-close 228.45
stock-tracker export-csv 1 --output trades.csv
stock-tracker import-csv 1 trades.csv --dry-run
stock-tracker serve --host 127.0.0.1 --port 8000
```

## Key API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Liveness probe |
| `GET` | `/ready` | Database readiness probe |
| `GET` | `/metrics` | Prometheus metrics |
| `POST` | `/api/v1/demo/seed` | Create/fetch sample demo portfolio |
| `POST` / `GET` | `/api/v1/portfolios` | Create / list portfolios |
| `GET` / `PATCH` / `DELETE` | `/api/v1/portfolios/{id}` | Read / update / delete portfolio |
| `POST` / `GET` | `/api/v1/portfolios/{id}/transactions` | Record (idempotent) / list (filtered, paginated) transactions |
| `PATCH` / `DELETE` | `/api/v1/portfolios/{id}/transactions/{tx_id}` | Edit / delete with chronological validation |
| `GET` | `/api/v1/portfolios/{id}/summary` | Holdings, tax lots, P&L, allocations (`?method=FIFO\|WEIGHTED_AVG`) |
| `GET` | `/api/v1/portfolios/{id}/analytics` | Sharpe, volatility, max drawdown, HHI, win rate, equity curve |
| `GET` | `/api/v1/portfolios/{id}/realized-pnl` | Closed trade realized P&L ledger |
| `POST` | `/api/v1/portfolios/{id}/rebalance` | Compute rebalancing trade plan |
| `POST` | `/api/v1/portfolios/{id}/refresh-prices` | Refresh quotes with cache & circuit breaker |
| `PUT` / `GET` | `/api/v1/prices/{symbol}` | Manual price upsert / cached quote lookup |
| `POST` | `/api/v1/prices/{symbol}/history` | Bulk historical close price upsert |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/v1/portfolios/{id}/watchlist` | Watchlist target price alerts |
| `POST` | `/api/v1/portfolios/{id}/import/csv` | Atomic CSV import (`?dry_run=true` supported) |
| `GET` | `/api/v1/portfolios/{id}/export/csv` | Formula-safe CSV export |
| `GET` | `/api/v1/portfolios/{id}/export/json` | Full JSON backup export |

## Configuration

See [.env.example](.env.example) for all environment variables, including `DATABASE_URL` (SQLite default or PostgreSQL), `API_KEY`, `RATE_LIMIT_PER_MINUTE`, `OFFLINE_MODE`, `PRICE_CACHE_TTL_SECONDS`, and `RISK_FREE_RATE_ANNUAL`.

## Running Tests

```bash
pytest -v
```

