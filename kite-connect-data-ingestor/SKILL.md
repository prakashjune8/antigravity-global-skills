---
name: kite-connect-data-ingestor
description: Ingest Zerodha Kite Connect historical/intraday candles and NSE/MCX Bhavcopy CSV files into the DuckDB vault (D:\GannMarketVault) with API rate-limit pacing, safe date-range chunking, WebSocket live streaming, Zero-OHL normalization, and strict bullion exclusion. Use when building or debugging Zerodha Kite or Bhavcopy market data ingestion pipelines.
---

# Kite Connect & Bhavcopy Market Data Ingestor

Use this skill when fetching Indian market OHLCV data from Zerodha Kite Connect or importing NSE/MCX Bhavcopy CSVs into DuckDB (`D:\GannMarketVault`).

## Core Rules

1. **API Rate-Limit Pacing (Prevent HTTP 429)**:
   - Pace Kite Connect historical API requests (e.g., `<= 3` requests/sec with brief backoff on retry) so bursts never trigger `429 Too Many Requests`.
2. **Safe Date-Range Chunking**:
   - Split multi-year historical queries into Kite-safe windows (e.g., `60` days for 1-minute bars, `100–200` days for intraday intervals, `1–2` years for daily bars) and deduplicate on `(symbol, timeframe, timestamp)` when upserting into DuckDB.
3. **WebSocket Over Polling for Live Ticks**:
   - Use KiteTicker WebSocket streaming for live market quotes/ticks rather than repeated REST polling. Keep batch vault syncs scheduled strictly at app open, every 3 hours, and app close.
4. **Zero-OHL Normalization**:
   - Normalize index/Bhavcopy rows where `Open`, `High`, or `Low` are `0` or missing by anchoring valid `Close` values cleanly without introducing negative prices (`>= 0`).
5. **Absolute Bullion Exclusion**:
   - Strictly exclude **gold, silver, and all bullion instruments** before ingestion or storage. Permit only NSE/BSE indices, Nifty 50 options, MCX energy (Crude Oil, Natural Gas), and MCX base metals (Copper, Zinc, Aluminium, Lead).
