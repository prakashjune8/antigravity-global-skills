---
name: compact-ui-canvas-space
description: Modernize desktop app menu bars, group tools and overlays into compact single-row dropdowns, add Esc/outside-click popover dismissal, collapsible drawers, and a Zen / Full-Canvas focus mode to maximize chart viewing area. Use when streamlining cluttered toolbars or maximizing graph canvas space in desktop charting apps.
---

# Compact UI & Maximum Canvas Space Architecture

Use this skill when modernizing dense desktop toolbars, eliminating multi-row chrome bloat, and maximizing unobstructed chart visualization space.

---

## 1. Slim Single-Row Menu Bar Rules

1. **One Clean Row**: Keep the top bar compact (`padding: 4px 8px`, `gap: 6px`, tight monospace typography) and avoid multi-row button wrapping that steals vertical chart height.
2. **Everyday Controls Front & Center**: Keep only high-frequency controls directly on the bar — Instrument/Timeframe selector, `🛠 Tools ▾`, `🗂 Overlays ▾`, core viewport actions (`+ / - / 1:1 / Origin / ▶ Latest / Auto-Fit Y`), custom `₹/sq` input, `⛶ Zen` focus toggle, and `Vault`.
3. **Grouped Dropdown Menus**:
   - **`🛠 Tools ▾`**: Drawing tools (`8*1`–`1*8` angles), manual seeds, precision crosshair, SutraScale verifier, and action plugins.
   - **`🗂 Overlays ▾`**: Chart display mode, individual visual overlays (patterns, volume, `1×1` ray, genesis nodes, swings, octaves) with `✓ ON / OFF` toggles and active count badge, plus four-sided axis ruler toggles.
4. **Clean Popover Dismissal**: Every dropdown menu or popover must close automatically on **outside click** and on pressing **`Escape`** so menus never linger over candles.

---

## 2. Collapsible Panels & Zen / Full-Canvas Focus Mode

1. **Collapsible Floating Drawers**: Place detailed editors (e.g., Drawn Angles list, Seed setup) inside collapsible drawers anchored clear of the left/right price rulers and the top-right `1/8-inch (x, y)` corner readout box.
2. **Zen / Full-Canvas Focus Mode (`⛶ Zen`)**:
   - Provide a one-click **Zen Mode** toggle that hides the top toolbar, bottom Water-Flow strip, and secondary HUD chrome to dedicate the maximum screen area to live chart reading and angle analysis.
   - Display a tiny, unobtrusive floating **`Exit Zen (Esc)`** pill in the corner so the user can return to full controls instantly.
   - Keep the **top-right `BASE-UNIT (1/8" SQ)` corner readout** on the **top-most UI layer (`zIndex: 110`)** above canvas candles, overlays, and angle rays, docked cleanly below/beside the top bar and `[x, y]` coordinate pill so readouts never overlap.
   - Include a persisted one-click **Transparent / Opaque** toggle directly on the `BASE-UNIT (1/8" SQ)` card (and mirrored inside `⚖️ Scaling ▾`) so users can switch between a semi-transparent backdrop (keeping candles and `1/8"` grid lines visible underneath) and a solid high-contrast opaque card.

---

## 3. Non-Negotiable Core Guardrails

UI streamlining must **never** alter underlying math, data, or market guardrails:
- **Origin & Quadrant I**: Permanently fixed at `(0, 0)` in Quadrant I (`+x >= 0`, `+y >= 0`), strictly non-negative prices (`>= 0`).
- **Framing & Scale**: Preserve `+10%` dynamic upper ceiling headroom, `20%` bottom viewport cushion below `0`, symmetric Auto-Fit Y centering, custom `₹/sq` scale input lock, and top-right `1/8-inch (x, y)` corner readout.
- **Manual Seeds**: Keep manual `(time, price)` seeds (`1M → 1W → 1D` drilldown) strictly untouched with zero auto-seed overrides.
- **Indian Market Scope**: NSE/BSE indices, Nifty 50 options, MCX energy & base metals only — **strictly excluding gold, silver, and bullion**.
