---
name: kite-connect-data-ingestor
description: Ingest Zerodha Kite Connect 1-minute historical and live WebSocket market data plus NSE UDiFF and MCX Bhavcopy files into DuckDB (D:\GannMarketVault) with 2026 API rate-limit pacing, 60-day chunking, IST alignment, timeframe isolation, Zero-OHL normalization, and strict bullion exclusion. Use when building or debugging Zerodha Kite or Bhavcopy ingestion pipelines.
version: "2026.12"
updated: "2026-12-04"
---

# Kite Connect & Bhavcopy Market Data Ingestor (2026 Standards)

Use this skill when fetching Indian market OHLCV data from **Zerodha Kite Connect** or importing **NSE UDiFF / MCX Bhavcopy** files into DuckDB (`D:\GannMarketVault\04_VAULT_DB\gann_market_data.duckdb`).

---

## 1. Zerodha Kite Connect 2026 Historical & Live Data Rules

1. **1-Minute Historical Chunking (`60`-Day Hard Limit)**:
   - Kite Connect caps `minute` (`1m`) historical API calls at **`60` calendar days per request** (`100–200` days for `5m`/`15m`/`60m`, `1–2` years for `day`).
   - Always split multi-year downloads into sequential `<= 60`-day windows per instrument token (bulk multi-token historical requests are not supported).
2. **API Rate-Limit Pacing (Prevent HTTP `429`)**:
   - Historical data endpoint limit: **`3` requests per second**.
   - Enforce a **`0.4s` minimum delay** (`time.sleep(0.4)`) between sequential calls plus exponential backoff on HTTP `429 Too Many Requests` / `NetworkException`.
3. **Live Ticks via WebSocket (`KiteTicker`) — Never Poll Historical REST**:
   - Kite's Historical API is strictly for **backtesting**; live 1-minute bars are not instantaneously committed to the historical endpoint on minute close.
   - Stream real-time ticks over **`KiteTicker` WebSocket** and aggregate 1-minute OHLCV bars locally in memory before flushing to DuckDB on scheduled checkpoints.
4. **IST (`UTC+05:30`) Exchange Session Alignment**:
   - Store and align all intraday timestamps strictly in **Indian Standard Time (`IST`, `UTC+05:30`)**:
     - **NSE / BSE Equities & Indices / Nifty 50 Options**: `09:15 – 15:30 IST`
     - **MCX Energy & Base Metals**: `09:00 – 23:30 / 23:55 IST` (seasonal US DST shift)
   - Preserve full `YYYY-MM-DD HH:MM:SS` precision for intraday rows (`1m`, `5m`, `15m`, `60m`) and `YYYY-MM-DD` for `1D` daily rows.

---

## 2. Timeframe Isolation & Data Hygiene in DuckDB

1. **Strict `timeframe` Column Isolation (Zero `1D -> 15m` Leakage)**:
   - Every row in `market_data` MUST carry an explicit `timeframe` tag (`'1D'`, `'1W'`, `'1M'`, `'60m'`, `'15m'`, `'5m'`, `'1m'`) and deduplicate on `(instrument_token, timestamp, timeframe)`.
   - Never allow daily (`1D`) midnight rows to be returned for intraday (`60m`, `15m`, `5m`, `1m`) queries; only allow upward aggregation from equal or finer stored timeframes.
2. **Zero-OHL & Non-Negative Price Normalization**:
   - Normalize Bhavcopy/index rows where `Open`, `High`, or `Low` are `0` or missing by anchoring to valid `Close` values while enforcing strictly non-negative prices (`>= 0`).
3. **Absolute Bullion Exclusion (Unbreakable Guardrail)**:
   - Strictly exclude **gold, silver, and all bullion instruments** (`GOLD`, `SILVER`, `BULLION`, `XAU`, `XAG`, `GOLDM`, `SILVERM`, etc.) at **both ingestion and query boundaries**.
   - Permitted instruments only: **NSE/BSE indices**, **Nifty 50 options**, **MCX energy futures** (Crude Oil, Natural Gas), and **MCX base metals futures** (Copper, Zinc, Aluminium, Lead).

---

## 3. Drafting Desk Integration Guardrails

- Keep Quadrant I origin fixed at `(0, 0)` (`+x >= 0`, `+y >= 0`), non-negative prices (`>= 0`), `+10%` upper ceiling headroom, `20%` bottom viewport cushion, custom `₹/sq` input, top-layer `1/8-inch (x, y)` corner readout, and manual `(time, price)` seeds (`1M → 1W → 1D`) completely untouched during ingestion or refresh.
