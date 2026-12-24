# myPortfolio

> **Version**: `v3.22.6` (`20261224_1454`) · **Cloudflare Worker**: `v3.19.1` · **Live App**: [ahneth.github.io/myPortfolio](https://ahneth.github.io/myPortfolio/index.html)

**myPortfolio** is a personal, zero-build, multi-currency stock & ETF portfolio tracker, dividend analyzer, and valuation workbench designed as a mobile-first dark obsidian FinTech Progressive Web App (PWA) hosted on GitHub Pages and backed by a unified Cloudflare Pages Worker.

---

## Key Features

### Home & Portfolio Analytics
- **Portfolio Performance & Benchmark Overlay**: Monthly Balance and Accumulative Total Return (`$` & `%`) charts with optional live benchmark overlays (`2800.HK`, `VOO`, `VWRA.L`) that dynamically rebase to the active zoomed viewport.
- **Asset Allocation Treemap**: Zero-dependency squarified treemap sorted descending by market value across **Ticker**, **Sector**, and **Currency**, with a docked selection detail strip.
- **P&L, Dividends, Buy/Sell & Fees Scorecard**: Stacked Unrealized P&L (period-specific change), Realized P&L, and Dividends chart with dashed Net Total line across **Monthly / Quarterly / Yearly** granularities, paired with a full periodic trade/win-rate scorecard table.
- **Action Radar**: Highlights actionable alerts (`STOP BREACHED`, `TARGET HIT`, `EX-DIV`, `STALE SELL/STOP PIN`, and Watchlist `ENTRY HIT`).
- **Privacy Mode (`Hide $`)**: One-tap masking of monetary values, share counts, and average costs across KPIs, charts, Scorecard, tables, and inspectors while preserving percentages and market prices.

### Holdings & Watchlist Charts
- **Monthly & Daily 3M Candlestick Views**: Floating `[Monthly | Daily 3M]` toggle right beside `[Reset] [−] [+]`.
  - **Monthly View**: High–Low band, Monthly Close, 3M SMA, dynamic visible-range Log-Linear Regression Channel (`+1σ / -1σ`), P/L Cushion shading, Ex-Dividend markers, Buy/Sell markers, and Monthly Volume bars.
  - **Daily 3M View**: Native zero-dependency daily OHLC candlesticks with **EMA 20**, **EMA 60**, Daily Volume bars, exact-day **Buy (Blue X)** & **Sell (Red X)** markers, and tight candle-focused Y-axis auto-scaling (with up to 1Y zoom-out).
- **Gesture-First Zoom & Pan**: Touch pinch/spread zoom, horizontal swipe pan, desktop Ctrl+Wheel / drag pan, persistent viewport state across live price updates and ticker switches, vertical + horizontal dotted Close crosshair, and docked below-chart OHLCV inspector strips.
- **Persistent Sector Ordering & Last Selection**: Drag-and-drop custom sector order synced across Holdings, Watchlist, Trades Buy & Sell Matrix, and Fundamentals; remembers your last selected ticker on Holdings and Watchlist across reloads.

### Fundamental Analysis & Intrinsic Valuation
- **Live Yahoo Finance Fundamentals**: Fetches P/E, Forward P/E, EPS, Book Value/Share (BVPS), Market Cap, Debt/Equity, ROE, Free Cash Flow & FCF/Share, Dividend Yield, and 52W High/Low via Cloudflare Worker (`?type=fundamentals`) with automatic cross-currency FX normalization (e.g., CNY/USD reporting → HKD trading currency).
- **Interactive Valuation Controls & Model Selection**: Live-adjustable **5Y Growth (%)**, **Discount Rate (%)**, **Terminal Growth (%)**, and **Graham Multiplier (×)** above the table, clickable per-ticker **DCF Fair Value** vs. **Graham Number** selection (with smart defaults by market, sector, and market cap), **Current Price**, and dynamic **Margin of Safety** badges grouped by collapsible sector.

### Dividends & Trades
- **Historical & 12M Projected Dividend Cashflow**: Full historical actual payouts (solid) alongside 12-month forward projections (translucent), defaulting to a 24-month window (`12M lookback + 12M projected`) with zoom/pan scrollback, ticker filter, Stacked/Total toggle, and per-month ticker breakdown.
- **Dividend Payout Logs**: Auto-reconciled entitlements from verified HKEX/exchange baselines + live Yahoo Finance dividend events, with `Est` indicators on estimated payment dates and `UNPAID` status for pending payouts.
- **Trades Tab**: Inline Trade Simulation, collapsible sector-grouped Buy & Sell Matrix (Monthly/Quarterly/Yearly), Historical Portfolio Balance & Cashflows chart, and searchable Transaction Audit Log.

---

## Architecture

### Modular Frontend (GitHub Pages — Flat 12-File Root)
`index.html` loads external `styles.css` and 7 ordered `<script defer>` modules with `?v=<buildId>` cache-busting and offline PWA caching via `sw.js`:

| File | Role |
| :--- | :--- |
| `index.html` | App shell, responsive Tailwind layout, tabs, and modals |
| `styles.css` | Custom obsidian FinTech theme tokens, sticky columns, and mobile layout rules |
| `version.js` | Version metadata, build ID, and release registry |
| `logger.js` | Runtime diagnostics, 8-point health check, and structured log table |
| `utils.js` | Currency/FX formatting, Privacy Mode helpers, and math utilities |
| `api.js` | Cloudflare Worker & Yahoo Finance clients (quotes, 15Y monthly history, 1Y daily OHLCV, dividends, news, fundamentals) |
| `portfolio.js` | FIFO lot accounting, multi-currency portfolio valuation, quant signals, and dividend reconciliation |
| `charts.js` | Chart.js 4.4 controllers, native candlestick & HUD crosshair plugins, true data-slice zoom/pan, and squarified treemap |
| `app.js` | Tab renderers, sector drag-and-drop, modals, valuation controls, backup/restore, and event wiring |
| `sw.js` | Network-first PWA Service Worker for same-origin App Shell assets |
| `manifest.json` | Web App Manifest for Android/iOS home-screen installation |
| `README.md` | Project documentation (auto-synced to current release version) |

### Backend (`_worker.js` on Cloudflare Pages)
Deployed at `https://myportfolio-quotes.pages.dev`, providing:
- `/?symbols=...` — Live Yahoo Finance quotes
- `/?type=history&symbols=...` — 15-year monthly OHLCV bars + dividend events
- `/?type=dividends&symbols=...` — Dividend schedules & quote metadata
- `/?type=news&symbols=...` — Live company & ETF news with catalyst/sentiment scoring
- `/?type=fundamentals&symbols=...` — Yahoo `quoteSummary` fundamentals with Cookie+Crumb auth & FX normalization
- `/?url=https://query1.finance.yahoo.com/...` — Direct Yahoo Finance pass-through (used for on-demand 1Y daily OHLCV)

---

## Deployment

1. **Web App (GitHub Pages)**: Extract the latest `myPortfolio_vX.Y.Z_YYYYMMDD_HHMM.zip` flat into the repository root and push to GitHub Pages.
2. **Cloudflare Worker** *(only when `_worker.js` changes)*: Upload `myportfolio_cf_worker_vX.Y.Z.zip` to the `myportfolio-quotes` Cloudflare Pages project.
3. **Verification**: Run `python3 sync_bundle.py` before packaging to validate syntax across all 7 JS modules, verify load order, and sync `?v=<buildId>` and `README.md`.

---

## Changelog

- **v3.22.6 (`20261224_1454`)**: Split 1D/1M Change and Total Change onto dedicated rows in the 2-column Holdings & Watchlist chart inspector grids so percentages never truncate on mobile.
- **v3.22.5 (`20261224_1302`)**: Standardized Holdings & Watchlist below-chart inspector strips into fixed 2-column grids under the period header (Daily: Open/Low/High/Close + EMA20/EMA60/Vol/Avg Cost; Monthly: Close/Low/High + 3M SMA/Vol/Avg Cost) to prevent layout jumping; added root `README.md` with release changelog.
- **v3.22.4 (`20261224_0932`)**: Persist last selected Holdings and Watchlist chart tickers across reloads (`localStorage` + `state.settings`).
- **v3.22.3 (`20261224_0858`)**: Added exact-day Buy (Blue X) and Sell (Red X) trade markers and docked inspector pills on the Daily 3M candlestick chart.
- **v3.22.2 (`20261224_0848`)**: Moved the **Monthly | Daily 3M** switch into the floating top-right chart toolbar to the left of **Reset**.
- **v3.22.1 (`20261224_0836`)**: Tightened Daily Candlestick Y-axis auto-scaling to visible candles, EMA 20, and EMA 60.
- **v3.22.0 (`20261223_2330`)**: Added **Monthly | Daily 3M** switch with native daily candlesticks, EMA 20, EMA 60, and 1Y on-demand daily OHLCV fetching.
- **v3.21.4 (`20261217_0940`)**: Fixed Privacy Mode (`Hide $`) so it immediately masks the Home **P&L, Dividends, Buy/Sell & Fees Scorecard**.
- **v3.21.2 – v3.21.3 (`20261208`)**: Added horizontal dotted price crosshair pinned to the selected month's Close price on Holdings & Watchlist charts.
- **v3.21.0 – v3.21.1 (`20261207 – 20261208`)**: Refactored `index.html` to true external CSS & JS loading (`2,876` lines vs. `20,861` lines) and fixed `defer` startup order.
- **v3.19.0 – v3.20.0 (`20261207`)**: Added live Yahoo Finance fundamentals (`_worker.js` v3.19.1 with Cookie+Crumb & FX normalization), configurable Graham/DCF parameter bar, Current Price column, collapsible sector grouping, and clickable per-ticker DCF vs. Graham model selection with smart defaults.
- **v3.18.0 – v3.18.1 (`20261203 – 20261204`)**: Dynamic visible-range regression channel, full historical dividend lookback scrollback (`12M+12M` default), and `Est` indicator for estimated dividend pay dates.
- **v3.15.0 – v3.17.6 (`20261203`)**: Unobstructed below-chart detail strips, compact integer Y-axes, gesture-first pinch/swipe zoom & pan with `[Reset] [−] [+]` controls, persistent viewports across price updates/ticker switches, and true data-slice viewports.
- **v3.10.0 – v3.14.1 (`20261128 – 20261202`)**: Removed auto-generated Buy targets, added Monthly Volume bars, drag-and-drop custom sector ordering, squarified Asset Allocation Treemap, and moved Scorecard with stacked P&L chart to Home.
