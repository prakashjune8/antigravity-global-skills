---
name: desktop-app-builder
description: End-to-end 6-stage workflow for designing, implementing, verifying, packaging into standalone Windows executables (.exe), and handing over desktop applications with zero errors, low RAM overhead, and clean GitHub synchronization. Use when building, upgrading, or shipping Windows desktop apps (PyWebView, CustomTkinter, PyQt, Electron, or React/TypeScript + Python hybrids).
---

# Desktop App Execution & Completion Skill (6-Stage Workflow)

Follow this disciplined 6-stage workflow whenever building, modifying, or shipping a Windows desktop application from start to finish.

---

## Stage 1 — Scope & Modular Design

Before editing any code:
1. **Decompose Into Isolated Modules**: Separate UI presentation, state management, domain/math engines, data ingestion/storage, and desktop shell wrappers into loosely coupled modules with explicit interfaces.
2. **Enforce One-Way Data Pipelines**: Route data strictly in one direction:
   `ingest -> normalize -> validate -> store -> render`
3. **Define Invariants Upfront**: Document non-negotiable domain constraints (e.g., coordinate bounds, data filters, user-controlled overrides) before touching source files so downstream changes never silently break them.

---

## Stage 2 — Incremental Implementation

1. **One Milestone at a Time**: Implement and complete a single focused milestone before moving to the next.
2. **Zero Regressions**: Do not alter or break existing working modules outside the milestone's scope.
3. **No Dead Placeholders**: Never leave half-wired buttons, stubbed handlers, unused imports, or broken UI controls behind. Every visible control must be wired end-to-end.

---

## Stage 3 — Resource & Memory Guardrails

1. **No Short-Interval Polling**: Avoid continuous few-second background polling loops that bloat RAM and wake the CPU unnecessarily. Prefer event-driven triggers or scheduled checkpoints (e.g., on app open, periodic multi-hour intervals, and on app close).
2. **Low RAM Footprint**: Virtualize or frustum-cull large datasets, bound in-memory caches, and avoid duplicating large arrays across IPC boundaries.
3. **Separate User Data from App Binaries**: Keep user databases (e.g., DuckDB/SQLite), drop-in folders, logs, and config files strictly outside the compiled executable and temporary PyInstaller `_MEI` extraction directories.
4. **Clean Startup & Shutdown Hooks**: Ensure background threads, file handles, and database connections initialize gracefully on launch and flush/close cleanly on exit.

---

## Stage 4 — Automated Verification Gate

After every substantive feature change, run the full verification gate until **0 errors** remain:
1. **Static Type-Checking**: Run `npx tsc --noEmit` (for TypeScript frontends) and/or Python syntax/type checks.
2. **Production Bundling**: Run `npm run build` (Vite/Webpack) and confirm clean asset emission into `dist/`.
3. **Targeted Functional Checks**: Verify key edge cases, math invariants, and runtime paths (no silent NaN/Infinity propagation, no broken IPC bridges).
4. **Never Ship on Red**: Fix every compiler, bundler, or runtime error before proceeding to Stage 5.

---

## Stage 5 — Standalone Packaging

1. **Locked-Process Recovery (Windows)**: Before rebuilding a Windows `.exe`, gracefully stop any running instance of the executable so PyInstaller can overwrite it cleanly:
   `Stop-Process -Name '<AppName>' -Force -ErrorAction SilentlyContinue`
2. **Unified Build Pipeline**: Package cleanly into a standalone Windows `.exe` (e.g., PyInstaller `--onefile --noconsole`) including:
   - Compiled frontend bundle (`--add-data=dist;dist`)
   - Custom application icon (`.ico`)
   - All required `--hidden-import` and search-path hooks
3. **Artifact Integrity Check**: Confirm the compiled `.exe` exits with code `0`, verify its output path and non-zero file size, and verify desktop shortcuts/launchers point to the updated binary.

---

## Stage 6 — Version Control & Plain-English Handover

1. **Inspect & Commit**: Check `git status`, stage only intentional project changes (respecting `.gitignore` for build artifacts, caches, and user databases), and commit with a clear milestone message.
2. **Push & Sync**: Push to the active remote branch and run the global GitHub synchronization script when applicable.
3. **Plain-English Handover**: Report concisely to the user in clear, non-technical English:
   - What was built or improved
   - What verification checks passed (`0` errors)
   - Confirmation of the packaged `.exe` and GitHub sync
