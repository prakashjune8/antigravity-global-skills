---
name: frontend-design-polish
description: Maintain uncluttered, drafting-paper visual craft for the W.D. Gann Drafting Desk canvas, toolbars, modals, and non-obstructive HUD overlays (including the top-right 1/8-inch (x, y) box and seed HUD). Use when styling, refining, or reviewing Gann Drafting Desk UI/UX components.
---

# Frontend Design Polish (Gann Drafting Desk)

Use this skill when designing, refining, or auditing the visual craft and usability of the Gann Drafting Desk interface.

## Core Design Rules

1. **Authentic Drafting-Paper Hierarchy**:
   - Preserve the warm drafting-paper aesthetic (`#F7F6F0` paper canvas, muted K&E green gridlines, crisp charcoal ink typography) so price candles, Gann rays, and swing markers always remain the visual focal point.
2. **Non-Obstructive Overlays**:
   - Keep floating HUDs (such as the top-right `1/8-inch (x, y)` corner readout box, vault sync status badge, and manual seed inspection banner) compact, semi-transparent, and anchored to corners/edges so they never block active candles, wicks, or `1×1` rays.
3. **Legible Monospace Precision**:
   - Use clean, high-contrast monospace labels for coordinates, prices (`₹`), dates, and scale readouts; avoid tiny unreadable text or clashing badge colors.
4. **Zero Visual Clutter**:
   - Group related toolbar actions logically with clear active/locked states (e.g., `Auto-Fit Y`, custom `₹/sq` lock, `SutraScale` modal) and avoid generic, overcrowded dashboard chrome.
