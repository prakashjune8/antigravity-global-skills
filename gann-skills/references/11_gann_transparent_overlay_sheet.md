---
updated: "2026-12-04"
version: "2026.12"
---

# 11 — Gann Transparent Overlay Sheets (Standard & Custom User-Defined)

> **Primary Basis**: W.D. Gann's Master Transparent Cellophane/Vellum Overlays (*W.D. Gann Master Stock Market & Commodity Courses*, *How to Make Profits in Commodities*) adapted for digital Quadrant I precision drafting on Indian markets.

---

## 1. General Standard Transparent Overlay Sheets

In W.D. Gann's original drafting room, master geometric calculators were etched onto **transparent cellophane/vellum sheets** and laid directly over a squared price-time chart to spot exact harmonic intersections without redrawing dozens of lines by hand.

### Supported Standard Master Sheets

| Standard Sheet | Base Dimension | Key Harmonic Subdivisions | Primary Use Case |
| :--- | :---: | :--- | :--- |
| **Square of 52** | `52 × 52` | `6.5 (1/8)`, `13 (1/4)`, `26 (1/2)`, `39 (3/4)`, `52 (1/1)` | Weekly charts (`52` weeks = 1 solar year) and annual/seasonal rhythm framing. |
| **Square of 90** | `90 × 90` | `11.25 (1/8)`, `22.5 (1/4)`, `30 (1/3)`, `45 (1/2)`, `60 (2/3)`, `67.5 (3/4)`, `90 (1/1)` | Quarterly cycles, daily swing geometry, and `45°/90°` balance intersections. |
| **Square of 144** | `144 × 144` | `18 (1/8)`, `36 (1/4)`, `48 (1/3)`, `72 (1/2)`, `96 (2/3)`, `108 (3/4)`, `144 (1/1)` | Gann's Master Square (`12²`) for major index campaigns (Nifty 50, MCX energy/base metals). |
| **Circle of 360** | `360°` Inscribed | Radial spokes & arcs at `30°, 45°, 60°, 90°, 120°, 135°, 180°, 225°, 270°, 315°` | Solar-year time-to-price harmonic arcs and natural turning clusters. |

### Anchoring & Live Scale Alignment
- **Exact Anchor Source**: Anchor any standard transparent sheet strictly to:
  1. The user's **manual `(time, price)` Lowest or Highest seed** (preserving `1M → 1W → 1D` drilldown precision with **zero auto-seed overrides**), OR
  2. Any **latched candle High or Low** (using the Weak Magnet `~20 px` latch or exact coordinate).
- **Dynamic Scale Synchronization**: Every sheet maps its vertical price height and horizontal time width directly to the active **`₹/sq` scale** (`pricePerUnit`) and live **top-right `1/8-inch (x, y)` corner readout**, so `1:1` isotropic geometry remains mathematically exact at every zoom level.

---

## 2. Custom User-Defined Transparent Overlay Sheets

Beyond the four classical master squares, traders often need bespoke transparent sheets tailored to a specific swing range or commodity contract rhythm.

### Configurable Custom Sheet Parameters
1. **Custom Price Span (`ΔP > 0`)**: Define any positive vertical price height in `₹` (or grid squares), strictly clamped so the bottom edge never drops below `₹0`.
2. **Custom Time Span (`ΔT > 0`)**: Define any positive horizontal duration in bars/grid columns (`>= 1`).
3. **Selectable Grid Subdivisions**:
   - **Eighths (`1/8` – `8/8`)**: Classical K&E Rule of Eighths (`12.5%` steps, highlighting the `50%` gravity center).
   - **Twelfths (`1/12` – `12/12`)**: Zodiac/monthly `30°` divisions (`8.33%` steps, aligning with `1/3`, `1/4`, `1/2`, `2/3`, `3/4`).
   - **Sixteenths (`1/16` – `16/16`)**: High-precision micro-harmonics (`6.25%` steps) for intraday and fine swing inspection.
4. **Selectable Internal Angle Rays**:
   - Choose any combination of rays from the full 15-angle set — Steep (`8*1`..`2*1`), Balance (`1*1`), and Slow (`1*2`..`1*8`) — to render inside the transparent sheet from its corner/origin anchors.
5. **Saved Custom Presets**:
   - Save named custom transparent sheet configurations (e.g., `"Nifty 144×144 Eighths"`, `"Crude 64×64 16ths"`, `"Copper 90×90 12ths"`) for instant one-click recall, editing, or deletion without rebuilding spans from scratch.

---

## 3. Shared Visual Hygiene & Mandatory Guardrails

1. **Adjustable Opacity (`15% – 60%`)**:
   - Keep transparent overlay sheets strictly within **`15%` to `60%` opacity** (default ~`30%`) so underlying candlesticks, wicks, volume bars, and individually drawn custom Gann angles remain crystal-clear and unobstructed.
2. **Clean Toggle in `🗂 Overlays ▾`**:
   - Manage standard and custom transparent sheets cleanly inside the **`🗂 Overlays ▾`** menu with per-sheet **Show/Hide** toggles and an opacity slider — never crowding the slim single-row top menu bar.
3. **Quadrant I & Non-Negative Price Floor**:
   - Origin permanently fixed at **`(0, 0)`** in **Quadrant I** (`+x >= 0`, `+y >= 0`).
   - Strictly **non-negative prices (`>= 0`)**: any downward transparent sheet or internal ray clamps cleanly at `₹0` on the baseline.
   - Preserve **`+10%` dynamic upper ceiling headroom** above active highs and the **`20%` bottom viewport cushion** below the `0` baseline.
4. **Zero Auto-Seed Overrides**:
   - Toggling, moving, or deleting a transparent overlay sheet must **never** alter or overwrite the user's locked manual Lowest/Highest `(time, price)` seeds.
5. **Indian Market Scope (Strict Bullion Exclusion)**:
   - Apply strictly to **NSE/BSE indices**, **Nifty 50 options**, **MCX energy futures** (Crude Oil, Natural Gas), and **MCX base metals futures** (Copper, Zinc, Aluminium, Lead).
   - **Absolute Exclusion**: Strictly exclude **gold, silver, and all bullion instruments** across all standard sheets, custom presets, and studies.

---

## 4. 2026 Desktop UI & Canvas Implementation Blueprint

1. **Dedicated Controls Inside `🗂 Overlays ▾`**:
   - **Standard Sheet Selector**: Quick ON/OFF pills for `Square of 52`, `Square of 90`, `Square of 144`, and `Circle of 360`, anchored to the active manual seed (`L` / `H`) or user-clicked candle High/Low.
   - **Custom Sheet Builder**: Compact inline inputs for custom Price Span (`ΔP`), Time Span (`ΔT`), Subdivision Grid (`8ths`, `12ths`, `16ths`), selectable angle rays (`8*1..2*1`, `1*1`, `1*2..1*8`), and **Save / Recall / Delete Preset** (persisted in `localStorage`).
   - **Opacity Slider (`15% – 60%`)**: Live slider updating `ctx.globalAlpha` without recomputing candle geometry.
2. **Canvas Layer Ordering (`GannCanvas.tsx`)**:
   - Render transparent sheets on **Layer 2 (Chart Canvas)** strictly *behind* individual Custom Gann Angles and *above* the K&E 8×8 grid, hardware-clipped to Quadrant I (`x >= pan.x`, `y <= pan.y`, `price >= 0`).
   - Keep the top-layer Transparent/Opaque `BASE-UNIT (1/8" SQ)` readout (`zIndex: 110`) and Layer 4 cursor reticle unobstructed above all sheets.
