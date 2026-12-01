---
name: crash-recovery-diagnostics
description: Add plain-English crash logging (to a local logs/ folder), safe startup fallbacks for missing databases or config files, and clear non-silent error handling to standalone Windows desktop executables (.exe). Use when hardening desktop app startup, exception handling, or diagnostics.
---

# Crash Recovery & Diagnostics (Windows `.exe`)

Use this skill when hardening a standalone Windows desktop application so it remains easy to diagnose and recover years later without coding knowledge.

## Core Rules

1. **Plain-English Local Error Logs (`logs/`)**:
   - Hook global exception handlers (`sys.excepthook`, thread exception hooks, and API/bridge try-except wrappers) to write timestamped, plain-English error reports into a persistent `logs/` folder next to the app or vault (never inside temporary PyInstaller `_MEI` folders).
   - Each log entry should state **what failed**, **why in plain English**, and **what the user can check** (e.g., missing CSV folder, locked database file, or network offline), followed by the technical traceback.
2. **Safe Fallbacks for Missing Data or Config**:
   - If the DuckDB vault, drop inbox (`01_DROP_INBOX`), or config file is missing or unreadable on startup, recreate required directories gracefully or fall back to safe default settings and notify the user clearly instead of crashing.
3. **Never Fail Silently**:
   - Never swallow exceptions with bare `except: pass`. Surface concise, actionable status messages in the UI and record the full diagnostic entry in `logs/`.
