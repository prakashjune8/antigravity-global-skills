# 08 — Full 15-Angle Custom Gann Drawing (8*1–1*8) & Smart High/Low Latch

> **Module Location**: `src/modules/custom-angles/` (`CustomAngleEngine.ts`, `CustomAnglePanel.tsx`)
> **Primary Basis**: W.D. Gann Geometric Angle Construction (*The Basis of My Forecasting Method*, *How to Make Profits in Commodities*) combined with SutraScale Quadrant I precision drafting.

---

## 1. Full 15-Angle Specification & Unified Slope Formula

Draw **one angle at a time** in either **Buy Trend (`▲`)** or **Sell Trend (`▼`)** from any valid Quadrant I coordinate `(T0 >= 0, P0 >= 0)` using active scale `S = pricePerUnit` (`₹/sq`):

- **Buy Trend (`▲`)**: `P(k) = P0 + ((P / T) * S) * k`
- **Sell Trend (`▼`)**: `P(k) = P0 - ((P / T) * S) * k`, clamped cleanly at `₹0` on the horizontal baseline (never entering negative prices).
- **Steep Ray Viewport Clipping**: Steep `2*1`–`8*1` rays clip cleanly at the chart viewport top without ever forcing Auto-Fit Y to squash or flatten candles.
- **Custom `P*T` Ratio Support**: Arbitrary positive `P*T` ratios (e.g., `3*2`, `2*3`) use the exact same unified slope formula.

### Fixed 15-Color Palette (Identical Across Buy & Sell Trends)

| Group | Ratio | Label (Buy / Sell) | Permanent Fixed Color | Color Name |
| :--- | :---: | :---: | :---: | :--- |
| **Steep** | `8*1` | `▲ 8*1` / `▼ 8*1` | `#9F1239` | Deep Rose |
| **Steep** | `7*1` | `▲ 7*1` / `▼ 7*1` | `#A21CAF` | Fuchsia |
| **Steep** | `6*1` | `▲ 6*1` / `▼ 6*1` | `#4F46E5` | Indigo |
| **Steep** | `5*1` | `▲ 5*1` / `▼ 5*1` | `#0F766E` | Dark Teal |
| **Steep** | `4*1` | `▲ 4*1` / `▼ 4*1` | `#16A34A` | Vibrant Green |
| **Steep** | `3*1` | `▲ 3*1` / `▼ 3*1` | `#0284C7` | Sky Blue |
| **Steep** | `2*1` | `▲ 2*1` / `▼ 2*1` | `#EA580C` | Bright Orange |
| **Balance** | `1*1` | `▲ 1*1` / `▼ 1*1` | `#DC2626` | Crimson Red |
| **Slow** | `1*2` | `▲ 1*2` / `▼ 1*2` | `#2563EB` | Royal Blue |
| **Slow** | `1*3` | `▲ 1*3` / `▼ 1*3` | `#059669` | Emerald Green |
| **Slow** | `1*4` | `▲ 1*4` / `▼ 1*4` | `#D97706` | Burnt Amber |
| **Slow** | `1*5` | `▲ 1*5` / `▼ 1*5` | `#7C3AED` | Royal Purple |
| **Slow** | `1*6` | `▲ 1*6` / `▼ 1*6` | `#0891B2` | Deep Teal |
| **Slow** | `1*7` | `▲ 1*7` / `▼ 1*7` | `#DB2777` | Magenta Rose |
| **Slow** | `1*8` | `▲ 1*8` / `▼ 1*8` | `#334155` | Dark Slate |

---

## 2. Smart Anchor Placement Modes

1. **Any-Candle Nearest High/Low Weak Magnet (`~20 px` radius)**:
   - Measures pixel distance from cursor to nearby candles' `HIGH` and `LOW` wicks and latches onto whichever extreme is closer within `20 px`.
   - Moving more than `20 px` away cleanly releases into **Free Placement**.
2. **Any Open Point (`FREE` / `Ctrl` Bypass)**:
   - Hold `Ctrl` (or switch Snap Mode to `Free`) to bypass the magnet and place at exact cursor `(time/col, price)` clamped to Quadrant I (`x >= 0, price >= 0`).
3. **1/8-Inch Grid (`GRID`) & Active Manual Seed Quick-Place**:
   - Optional snap to `1/8-inch` grid intersections or one-click placement at the active Manual Lowest/Highest seed **without modifying or overwriting those manual seeds**.
4. **Live Pre-Click Preview & Individual Management**:
   - Displays a target highlight ring (`HIGH` / `LOW` / `FREE`), coordinate badge, and dashed ghost ray before clicking.
   - Lists every placed angle individually with **Show/Hide**, inline **Edit (`Col`, `Price ₹`)**, and **Delete** controls.
5. **Individual On-Graph Selection & Single-Angle Deletion**:
   - **Perpendicular Hit-Testing (`~9 px`)**: Outside Draw Mode and Seed Mode, hovering within `~9 px` of any visible ray highlights the single closest ray with a glow and compact hover badge (`Label | Date @ ₹Price | Click to select`).
   - **Bidirectional Sync**: Clicking a ray sets `selectedAngleId`, renders a thicker glowing highlight + prominent anchor ring, and scrolls/highlights its matching row in `CustomAnglePanel`; hovering/clicking a row in `CustomAnglePanel` highlights the corresponding ray on `GannCanvas`. Clicking empty canvas (`< 4 px` movement) clears selection without interfering with panning.
   - **Three Direct Single-Angle Deletion Paths** (never wiping other angles or manual seeds):
     1. Compact floating chart selection pill (`Edit`, `Hide`, `Delete`).
     2. Pressing `Delete` or `Backspace` while `selectedAngleId` is active (ignored inside text/number inputs).
     3. Right-clicking directly on any drawn ray to open a minimal context menu (`Edit Anchor`, `Hide Angle`, `Delete Angle`).

---

## 3. Guardrails Preserved

- **Indian Markets Only**: NSE/BSE indices, Nifty 50 options, MCX energy & base metals — **strictly excluding gold, silver, and bullion**.
- **Drafting Geometry**: Fixed `(0, 0)` Quadrant I origin, non-negative prices (`>= 0`), `+10%` upper ceiling headroom, `20%` bottom viewport cushion, custom `₹/sq` scale lock, top-right `1/8-inch (x, y)` corner readout, and untouched manual `(time, price)` seeds.
