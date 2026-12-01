---
name: scheduled-duckdb-vault-sync
description: Implement low-RAM scheduled DuckDB market vault synchronization (strictly on app open, every 3 hours while open, and on app close) with 01_DROP_INBOX CSV/Bhavcopy ingestion, Zero-OHL normalization, strict bullion exclusion, and PyWebView JS-Python bridge refresh badges. Use when wiring local market vaults to desktop UIs without continuous polling.
---

# Scheduled Low-RAM DuckDB Vault Synchronization

Use this skill when connecting a local DuckDB market data vault (`D:\GannMarketVault`) and drop-in CSV folder (`01_DROP_INBOX`) to a Windows desktop charting app without high-RAM polling loops.

## Core Architecture

1. **Three-Point Sync Schedule (Zero Short-Interval Polling)**:
   - **On App Startup**: Scan `01_DROP_INBOX`, ingest new CSV/Bhavcopy files into DuckDB, and check if the active symbol/timeframe has newer rows.
   - **Every 3 Hours While Open**: Run a single scheduled timer (`10,800` seconds) to check for new inbox files or DuckDB updates and refresh the active chart smoothly.
   - **On App Close**: Run a final flush/sync hook before cleanly closing DuckDB connections and exiting.
2. **Ingestion & Data Hygiene**:
   - Normalize Zero-OHL rows (`Open/High/Low == 0`) cleanly to valid non-negative prices (`>= 0`).
   - Deduplicate on `(symbol, timeframe, timestamp)` on upsert.
   - Enforce absolute **gold, silver, and bullion exclusion** before writing any row.
3. **Frontend Refresh & Recovery UX**:
   - Expose lightweight status/delta checks over the PyWebView JS-Python bridge (`window.pywebview.api`).
   - Show a subtle, non-obstructive status badge (e.g., `"Vault Synced"` / `"New Data Loaded"`) when new bars arrive, without resetting the user's manual seeds, locked custom scale, or Quadrant I `(0, 0)` origin.
   - Provide safe fallback modals if the vault directory is missing or needs backup/restore.
