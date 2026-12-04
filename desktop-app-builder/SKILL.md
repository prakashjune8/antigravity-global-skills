---
name: desktop-app-builder
description: End-to-end 6-stage workflow for designing, implementing, verifying, packaging into standalone Windows executables (.exe) using 2026 PyInstaller 6.x + Vite/React + PyWebView best practices, and handing over desktop applications with zero errors, low RAM overhead, locked-file recovery, and clean GitHub synchronization.
version: "2026.12"
updated: "2026-12-04"
---

# Desktop App Execution & Packaging Skill (6-Stage Workflow — 2026 Standards)

Follow this disciplined 6-stage workflow whenever building, modifying, or shipping a Windows desktop application (PyWebView + Vite/React + TypeScript + Python/DuckDB) from start to finish.

---

## Stage 1 — Scope & Modular Design

1. **Decompose Into Isolated Modules**: Separate UI presentation, Zustand state, domain/math engines (`SutraScaleEngine`, `CustomAngleEngine`, `TimeCycleEngine`), DuckDB data storage (`vault_manager.py`), and desktop shell (`desktop_app.py`).
2. **Enforce One-Way Data Pipelines**: `ingest -> normalize -> validate -> store (timeframe-isolated) -> render`.
3. **Lock Core Invariants Upfront**: Preserve Quadrant I origin at `(0, 0)` (`+x >= 0, +y >= 0`), non-negative prices (`>= 0`), `+10%` dynamic upper ceiling headroom, `20%` bottom viewport cushion, custom `₹/sq` scale input, top-layer `1/8-inch (x, y)` corner readout, manual `(time, price)` seeds (`1M → 1W → 1D`), and strict exclusion of gold, silver, and bullion.

---

## Stage 2 — Incremental Implementation

1. **One Milestone at a Time**: Complete and verify one focused milestone before moving to the next.
2. **Zero Regressions & Zero Dead Placeholders**: Never break working modules or leave unwired buttons/handlers behind.

---

## Stage 3 — Resource & Memory Guardrails

1. **No Short-Interval Polling**: Use 3-point scheduled syncs (App Open, Every 3 Hours, App Close) instead of frequent background polling loops.
2. **Low RAM Footprint**: Frustum-cull canvas rendering, use dirty-rectangle crosshair erasure, and keep user databases (`D:\GannMarketVault`), logs, and configs strictly outside the compiled `.exe` and `_MEIPASS` temp directories.

---

## Stage 4 — Automated Verification Gate

Never ship on red. After every substantive change, run until **0 errors** remain:
1. **Type-Checking**: `npx tsc --noEmit` (prepend portable Node runtime path on Windows if needed).
2. **Production Bundling**: `npm run build` (Vite emits relative-path assets into `dist/`).
3. **Backend / Storage Smoke Tests**: Verify DuckDB queries, timeframe isolation, and bullion exclusion guards return exact expected results.

---

## Stage 5 — Standalone Windows Packaging (2026 PyInstaller 6.x + Vite/React + PyWebView)

1. **Vite Relative Asset Paths**: Set `base: './'` in `vite.config.ts` so `pywebview` (WebView2/EdgeChromium) loads local JS/CSS bundles cleanly from `sys._MEIPASS` or a local loopback server.
2. **Spec-Driven PyInstaller 6.x Build**:
   - Maintain a versioned `.spec` file (e.g., `Gann_Drafting_Desk_v1.spec`) with explicit `datas` (`dist`), custom `.ico`, and Windows `pywebview` hidden imports (`clr`, `webview.platforms.winforms`, `duckdb`, `vault_manager`).
   - Always resolve bundled runtime assets via `sys._MEIPASS` with fallback to `os.path.abspath(".")` for dev mode.
3. **Windows Locked-File Recovery (`WinError 5` Prevention)**:
   - Before invoking PyInstaller, stop any running instance of the `.exe` and pause briefly so Windows releases the file handle:
     `Stop-Process -Name '<AppName>' -Force -ErrorAction SilentlyContinue; Start-Sleep -Seconds 2`
   - Run `python -m PyInstaller --noconfirm --distpath='<OutDir>' --workpath='<WorkDir>' '<App>.spec'` and confirm exit code `0`.
4. **Startup & Windows Defender Reliability**:
   - Keep `--onefile --noconsole` for single-click portability, or consider `--onedir` + Inno Setup if Defender `_MEIPASS` extraction latency becomes noticeable on end-user machines.
   - Always verify the final `.exe` path, non-zero size, and clean launch without console popups.

---

## Stage 6 — Version Control & Plain-English Handover

1. **Commit & Push**: Stage only intentional source changes (ignoring `build/`, `dist/`, `__pycache__/`, `.duckdb`), commit with a clear message, push to `origin`, and run `auto_project_github_sync.py`.
2. **Plain-English Handover**: Summarize clearly for the user what changed, what checks passed (`0` errors), and confirm the updated `.exe` and GitHub sync.
