---
name: web-tool-reverse-engineering
description: Systematically analyze and clean-room reverse-engineer public web tools, open-source codebases, UI/UX interaction patterns, data architectures, and performance optimizations to build superior, original implementations. Use when studying a web app, competitor UI, open-source tool, or workflow to extract its architecture, design craft, or efficiency principles.
---

# Web Tool, UI & Efficiency Reverse Engineering (Clean-Room Protocol)

Use this skill when studying a web application, open-source repository, UI/UX workflow, or high-efficiency tool to understand **how it works under the hood** and **re-engineer a cleaner, faster, original version** for our own projects.

---

## 1. Non-Negotiable Ethical & Clean-Room Boundaries

1. **Public & Authorized Surfaces Only**: Inspect only publicly accessible pages, documentation, open-source repositories, and user-provided screenshots/files. Never bypass authentication, paywalls, rate limits, CAPTCHAs, or access controls.
2. **Clean-Room Re-Implementation**: Extract **principles, interaction patterns, math, and architectural ideas** — never copy proprietary source code, trademarks, or copyrighted assets verbatim. Always author clean, original code tailored to our project's stack and guardrails.

---

## 2. The 4-Layer Reverse Engineering Workflow

### Layer 1 — UI/UX & Interaction Deconstruction
Map how the tool feels and guides the user:
- **Layout & Visual Hierarchy**: Grid proportions, primary focal canvas vs. secondary chrome, spacing rhythm, color contrast, and typography scale.
- **Micro-Interactions**: Hover states, keyboard shortcuts, drag/zoom/pan physics, snap tolerances, and immediate visual feedback (badges, reticles, tooltips).
- **Friction Audit**: Identify what makes the reference tool effortless — and where it is cluttered or slow so our version improves on it.

### Layer 2 — Architecture & Data-Flow Extraction
Infer the underlying system design from observable behavior or open-source code:
- **State Model**: Separate persistent domain state (data, user anchors/seeds, locked settings) from ephemeral UI state (cursor, hover, active drag).
- **One-Way Pipeline**: Map inputs to outputs cleanly (`input/ingest -> normalize -> compute/validate -> store -> render`).
- **Component Boundaries**: Identify isolated, reusable modules and explicit contracts/bridges between UI, math/domain engines, and storage.

### Layer 3 — Performance & Efficiency Teardown
Determine *why* a fast tool feels instantaneous:
- **Rendering Strategy**: Layer separation (static background/grid vs. dynamic data vs. 60fps cursor/overlay), offscreen caching/tiling, dirty-rectangle erasure, and viewport frustum culling.
- **Compute & Memory Discipline**: O(1) or binary-search lookups over sorted time series, avoiding unnecessary React re-renders during drag/hover (`requestAnimationFrame` + refs), and scheduled low-RAM syncs instead of tight polling loops.
- **Payload & Startup Efficiency**: Lazy-loaded heavy modules, compact data formats (DuckDB/Parquet/typed arrays), and minimal dependencies.

### Layer 4 — Clean-Room Blueprint, Build & Skill Harvesting
1. **Synthesize a Blueprint**: Summarize the extracted mechanics in a short, structured table (`Observed Capability -> Underlying Mechanism -> Our Improved Design`).
2. **Implement & Verify**: Build the original module cleanly in our target project, enforcing all project guardrails and passing automated verification (`npx tsc --noEmit`, `npm run build`, and targeted tests with `0` errors).
3. **Harvest Reusable Patterns**: If a newly discovered pattern is broadly reusable across future projects, save it as a focused `SKILL.md` in `~/.gemini/config/skills/` and mirror it to `GLOBAL_SKILL_LIBRARY`.
