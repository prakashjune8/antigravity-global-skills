# 08 — Individual Custom Gann Angles (1*1–1*8) & Smart High/Low Latch

> **Module Location**: `src/modules/custom-angles/` (`CustomAngleEngine.ts`, `CustomAnglePanel.tsx`)
> **Primary Basis**: W.D. Gann Geometric Angle Construction (*The Basis of My Forecasting Method*, *How to Make Profits in Commodities*) combined with SutraScale Quadrant I precision drafting.

---

## 1. Individual Custom Angles (`1*1` through `1*8`) & Fixed Color Map

Draw **one angle at a time** in either **Buy Trend** (upward) or **Sell Trend** (downward) from any valid Quadrant I coordinate `(anchorCol >= 0, anchorPrice >= 0)`:

- **Buy Trend (Upward)**: `P(k) = P0 + (scale / N) * k`
- **Sell Trend (Downward)**: `P(k) = P0 - (scale / N) * k`, clamped cleanly at `₹0` on the horizontal baseline (never entering negative prices).

| Ratio | Label (Buy / Sell) | Permanent Fixed Color | Color Name |
| :---: | :---: | :---: | :--- |
| **1*1** | `▲ 1*1` / `▼ 1*1` | `#DC2626` | Crimson Red |
| **1*2** | `▲ 1*2` / `▼ 1*2` | `#2563EB` | Royal Blue |
| **1*3** | `▲ 1*3` / `▼ 1*3` | `#059669` | Emerald Green |
| **1*4** | `▲ 1*4` / `▼ 1*4` | `#D97706` | Burnt Amber |
| **1*5** | `▲ 1*5` / `▼ 1*5` | `#7C3AED` | Royal Purple |
| **1*6** | `▲ 1*6` / `▼ 1*6` | `#0891B2` | Deep Teal |
| **1*7** | `▲ 1*7` / `▼ 1*7` | `#DB2777` | Magenta Rose |
| **1*8** | `▲ 1*8` / `▼ 1*8` | `#334155` | Dark Slate |

Colors remain identical across both Buy and Sell trends so each angle ratio is immediately recognizable at a glance.

---

## 2. Smart Anchor Placement Modes

1. **Any-Candle Nearest High/Low Weak Magnet (`~20 px` radius)**:
   - Measures Euclidean/vertical pixel distance from the cursor to nearby candles' `HIGH` and `LOW` wicks.
   - Automatically latches onto whichever extreme (`HIGH` or `LOW`) is closer within `20 px`.
   - Moving more than `20 px` away cleanly releases into **Free Placement**.
2. **Any Open Point on the Graph (`FREE` / `Ctrl` Bypass)**:
   - Holding `Ctrl` while moving/clicking (or switching Snap Mode to `Free`) bypasses the magnet and anchors at the exact cursor `(time/col, price)` coordinate clamped to Quadrant I (`x >= 0, price >= 0`).
3. **1/8-Inch Grid Intersection (`GRID`) & Active Manual Seed Quick-Place**:
   - Optional snap to exact `1/8-inch` K&E grid intersections (`col`, `row`), or one-click placement from the active Manual Lowest/Highest seed **without modifying or overwriting those manual seeds**.
4. **Live Pre-Click Preview**:
   - Renders a target highlight ring on latched `HIGH`/`LOW` wicks (or crosshair reticle for `FREE`/`GRID`), a compact coordinate badge (`Angle | Bar/Date | Price | Latch Type`), and a dashed ghost preview of the projected ray before clicking.

---

## 3. Individual Management & Guardrails

- **Per-Angle Controls**: Every placed angle appears in the Drawn Angles list with an individual **Show/Hide** toggle, **Delete** button, and inline **Edit (`Col`, `Price ₹`)** fine-tuning (strictly clamped `>= 0`).
- **Guardrails Preserved**: Fixed `(0, 0)` Quadrant I origin, non-negative prices, `+10%` dynamic upper ceiling, `20%` bottom viewport cushion, custom `₹/sq` scale lock, top-right `1/8-inch (x, y)` corner readout, untouched manual seeds, and strict exclusion of gold, silver, and bullion.
