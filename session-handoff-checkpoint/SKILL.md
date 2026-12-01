---
name: session-handoff-checkpoint
description: Generate a concise milestone handoff summary covering what was built, verified builds and Git commits, and next pending steps at the end of major work sessions so future sessions resume cleanly without re-scanning the entire repository. Use when wrapping up a milestone or preparing a session checkpoint.
---

# Session Handoff Checkpoint

Use this skill at the conclusion of a major development session or milestone so the next session can resume immediately with minimal context overhead.

## Handoff Checklist

Produce a compact, structured checkpoint containing exactly four sections:

1. **Completed Work**:
   - Bullet list of features/fixes completed, citing exact modified file paths and key behavior changes.
2. **Verification & Packaging Status**:
   - Confirmation of static checks (`npx tsc --noEmit`), production bundle (`npm run build`), standalone `.exe` rebuild status/path, and active Git branch + latest commit hash.
3. **Active Guardrails & Invariants**:
   - Brief reminder of project-critical constraints that must remain untouched (e.g., Quadrant I `(0, 0)` origin, non-negative prices, bullion exclusion, manual seed preservation).
4. **Next Pending Steps**:
   - Concrete, ordered list of the next 1–3 tasks to pick up in the following session so no repository-wide re-scan is needed.
