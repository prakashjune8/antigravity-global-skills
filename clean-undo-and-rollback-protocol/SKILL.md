---
name: clean-undo-and-rollback-protocol
description: Enforce complete, end-to-end Undo and Rollback across source files, Git history, compiled dist/ bundles, standalone Windows executables (.exe), and in-app transactional Ctrl+Z state stacks so undone changes never linger in the running application. Use whenever the user triggers an Undo, requests a rollback/revert, or asks for reliable in-app Undo.
---

# Clean Undo & Complete Rollback Protocol

## Purpose
When a user triggers an **Undo** (either via the IDE/agent Undo button or by asking to revert a recent change), reverting only source files on disk is **incomplete**—the previous `dist/` build, Git HEAD commit, and packaged desktop executable (`.exe`) still contain the undone feature. This skill mandates a **100% full-stack cleanup** so the undone change is completely removed from source, Git, build artifacts, and the live app binary.

---

## 1. Agent & Repository Full-Stack Undo Protocol

Whenever the user performs an Undo or asks to revert recent changes, execute every step in order:

1. **Audit the Working Tree vs. Git History**
   - Run `git status --short`, `git diff --stat`, and `git log -n 5 --oneline`.
   - Confirm whether the working tree holds the exact inverse of the undone commit(s) and check for any untracked files (`??`) left behind by the undone step—remove any orphaned untracked files from that step.
2. **Verify Clean Typecheck & Production Build (`dist/`)**
   - Run `npx tsc --noEmit` and `npm run build` (using the project's Node runtime) to guarantee `0` errors and overwrite stale `dist/` assets that still contain the undone code.
3. **Commit & Push the Clean Rollback**
   - Stage the reverted files and commit with a clear message (e.g., `Revert <commit>: completely remove undone changes`), then push to `origin` so GitHub matches the clean local state.
4. **Rebuild the Standalone Desktop Executable (`.exe`)**
   - Stop any running instance of the `.exe` (`Stop-Process -Name '<AppName>' -Force -ErrorAction SilentlyContinue; Start-Sleep -Seconds 3`) to avoid Windows `WinError 5` file locks.
   - Re-run PyInstaller (`python -m PyInstaller --noconfirm ...`) so the packaged `.exe` is freshly assembled from the clean `dist/` bundle and contains **zero trace** of the undone changes.
5. **Confirm Plain-English Completion**
   - Report the exact reverted commit, confirm `0` build errors, confirm the `.exe` rebuild timestamp, and confirm GitHub sync.

---

## 2. In-App Transactional Undo (`Ctrl+Z` / `↩ Undo`) Standard

When implementing Undo inside interactive canvas/drafting applications:

1. **Snapshot-Based Transactional Stack**
   - Maintain a bounded `undoStack` (e.g., max `30` immutable snapshots, low RAM overhead) capturing all user-authored entities (seeds, custom seeds, drawn angles, pinned dates, overlays, custom scale locks).
   - Push a labeled snapshot **before** every mutating action (`pushUndoSnapshot(label)`).
2. **Atomic Full Restoration on Undo**
   - `undoLastChange()` pops the latest snapshot and atomically restores every tracked field in a single `set(...)` call, simultaneously disarming any active pick/draw tool so zero ghost previews or partial artifacts remain on canvas.
3. **Keyboard & Toolbar Access**
   - Bind `Ctrl+Z` / `Cmd+Z` globally (guarded so it never hijacks native undo while typing inside `<input>`, `<textarea>`, or `<select>`).
   - Surface a compact `↩ Undo` toolbar button showing the available undo depth and disabled cleanly when the stack is empty.
