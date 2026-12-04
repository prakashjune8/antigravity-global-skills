---
name: scheduled-duckdb-vault-sync
description: Implement low-RAM scheduled DuckDB market vault synchronization (strictly on app open, every 3 hours while open, and on app close) with automated NSE UDiFF CSV/ZIP and MCX Bhavcopy normalization, DuckDB single-writer locking, timeframe isolation, Zero-OHL hygiene, strict bullion exclusion, and PyWebView JS-Python bridge refresh badges.
version: "2026.12"
updated: "2026-12-04"
---

# Scheduled Low-RAM DuckDB Vault Synchronization & Bhavcopy Normalization (2026 Standards)

Use this skill when connecting a local DuckDB market vault (`D:\GannMarketVault\04_VAULT_DB\gann_market_data.duckdb`) and drop-in inbox (`01_DROP_INBOX`) to a Windows desktop charting app without continuous high-RAM polling.

---

## 1. Automated NSE UDiFF & MCX Bhavcopy Normalization (2026 Format)

1. **NSE UDiFF Bhavcopy (`.csv.zip` & `.csv`)**:
   - SEBI-mandated **UDiFF** package naming: `BhavCopy_NSE_CM_0_0_0_YYYYMMDD_F_0000.csv.zip`.
   - Core standardized ISO columns: `TRADEDATE`, `SYMBOL`, `SERIES`, `ISIN`, `OPEN_PRICE`, `HIGH_PRICE`, `LOW_PRICE`, `CLOSE_PRICE`, `LAST_PRICE`, `PREV_CLOSE`, `TOTTRDQTY`, `TOTTRDVAL`, `TOTALTRADES`.
   - DuckDB can read compressed archives natively via `read_csv_auto(path, compression='zip')` without manual temp extraction.
2. **MCX Bhavcopy (`.csv` / `.zip` / `.xls`)**:
   - Core derivatives columns: `Date`, `Instrument Name` (`FUTCOM`, `OPTFUT`), `Symbol`, `Expiry Date`, `Option Type`, `Strike Price`, `Open`, `High`, `Low`, `Close`, `Volume (Lots)`, `Open Interest (Lots)`.
   - **Pre-Write Bullion Filter**: Drop all `GOLD`, `SILVER`, `BULLION`, `XAU`, `XAG` rows *before* inserting into DuckDB. Allow only NSE/BSE indices, Nifty 50 options, MCX energy (Crude Oil, Natural Gas), and MCX base metals (Copper, Zinc, Aluminium, Lead).
3. **Zero-OHL & Deduplication**:
   - Normalize rows with `Open/High/Low <= 0` cleanly to valid `Close` (`>= 0`).
   - Tag every row with explicit `timeframe` (`1D` for Bhavcopy) and upsert/deduplicate on `(instrument_token, timestamp, timeframe)` so daily bars never leak into intraday (`15m`, `5m`, `1m`) views.
   - Move successfully ingested files from `01_DROP_INBOX` to `02_PROCESSED_ARCHIVE`, and quarantine malformed files in `03_FAILED_OR_SKIPPED`.

---

## 2. DuckDB Single-Writer / Multi-Reader Concurrency Architecture

1. **Single-Writer Serialization**:
   - DuckDB permits **one active write connection** alongside multiple `read_only=True` readers.
   - Parallelize file downloads/parsing in Python if needed, but funnel all DuckDB writes through a **single sequential write worker** with retry backoff (`0.4s * attempt`) on transient lock contention.
2. **Guaranteed Handle Cleanup**:
   - Always wrap every `duckdb.connect(...)` call (both read-only queries and write batches) inside `try / finally: conn.close()` so Windows file locks are never leaked.

---

## 3. Three-Point Low-RAM Sync Schedule (Zero Short-Interval Polling)

1. **On App Open (Startup)**: Scan `01_DROP_INBOX`, ingest pending CSV/ZIP Bhavcopy files, and refresh the active symbol/timeframe if newer rows exist.
2. **Every 3 Hours While Open**: Run a single `10,800`-second timer to check for new files/rows and smoothly update the chart with a subtle `"Vault Synced"` badge.
3. **On App Close (Shutdown)**: Execute a final inbox flush/sync hook and close all DuckDB handles cleanly before process exit.

---

## 4. Non-Negotiable UI & Geometry Guardrails

- Vault refreshes must **never** alter the user's manual `(time, price)` seeds (`1M → 1W → 1D`), locked custom `₹/sq` scale, Quadrant I `(0, 0)` origin (`+x >= 0, +y >= 0`), non-negative price floor (`>= 0`), `+10%` upper ceiling headroom, `20%` bottom viewport cushion, or top-layer `1/8-inch (x, y)` corner readout.
- When native PyWebView returns `0` rows for a requested timeframe (e.g., `15m` when only `1D` is stored), never fall back to fake browser sample data—show a clean empty state explaining which timeframes are stored.
