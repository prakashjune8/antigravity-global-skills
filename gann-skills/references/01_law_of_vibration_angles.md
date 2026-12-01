# 01 — Law of Vibration, Geometric Angles & SutraScale Verification

> **Primary Authenticated Sources**:
> - *The Ticker and Investment Digest* (Vol. 5, No. 2, December 1909 — Richard D. Wyckoff interview with W.D. Gann)
> - *The Basis of My Forecasting Method* (W.D. Gann Master Stock Market Course, 1935)
> - *How to Make Profits in Commodities* (1942/1951)

---

## 1. The Law of Vibration (1909 Primary Principles)

W.D. Gann stated in his December 1909 *Ticker* interview that markets are governed by a mathematical Law of Vibration:
- Every stock, index, or commodity vibrates at its own characteristic rate of change (`ΔPrice / ΔTime`), like a resonant frequency.
- Vibration is not arbitrary; it reflects the underlying balance between supply, demand, and natural time intervals.
- By identifying the true **base vibration scale** (the price move per unit of time that produces clean geometric symmetry on a squared chart), future support, resistance, and turning points can be projected forward with mathematical precision.

---

## 2. True Squared Charts & Geometric Angles

On a **true squared K&E 8×8 drafting chart** (where 1 horizontal 1/8-inch square = 1 unit of time and 1 vertical 1/8-inch square = 1 unit of price):

| Gann Angle | Price : Time Ratio | Geometric Slope | Primary Role |
| :--- | :---: | :---: | :--- |
| **1×1 (Balance Line)** | `1 : 1` | `45°` | Master equilibrium angle; separates bull strength (above) from bear weakness (below). |
| **2×1** | `2 : 1` | `63.75°` | Fast bull advance / steep bear decline; strong momentum support/resistance. |
| **4×1** | `4 : 1` | `75°` | Parabolic acceleration; unsustainable over long durations. |
| **8×1** | `8 : 1` | `82.5°` | Extreme vertical blow-off / climax move. |
| **1×2** | `1 : 2` | `26.25°` | Secondary major support after a 1×1 break; key long-term trendline. |
| **1×4** | `1 : 4` | `15°` | Deep structural support/resistance in extended consolidations. |
| **1×8** | `1 : 8` | `7.5°` | Ultimate base support / long-term secular floor. |

### Core Angle Rules
1. **Rule of All Angles**: When price decisively closes across one angle (e.g., breaks below the `1×1` from a major low), it tends to seek the next lower angle (`1×2`), and vice versa.
2. **Angles from Zero (`0, 0`)**: Gann emphasized drawing `1×1` angles not only from exact swing highs and lows, but also from **Price = 0** directly beneath the exact date of a major top or bottom.
3. **Isotropic Integrity**: A `45°` (`1×1`) angle is only geometrically valid when `dx` and `dy` share an exact `1:1` physical pixel ratio on the drafting grid.

---

## 3. SutraScale Algorithmic Vibration Protocol

For Indian markets (NSE/BSE indices, Nifty 50 options, MCX energy & base metals — **strictly excluding gold, silver, and bullion**):

1. **Manual Seed Discipline (Zero Auto-Seed Overrides)**:
   - Anchor strictly from the user's manually selected `(time, price)` seed — either a **Lowest Low** (bullish anchor) or **Highest High** (bearish anchor).
   - **1M → 1W → 1D Drilldown**: Drill down from a macro Monthly (`1M`) or Weekly (`1W`) pivot into the exact Daily (`1D`) candle holding the true extreme so both exact turning date (`gridCol`) and price (`Low` / `High`) are preserved.
2. **Initial Speed Estimation**:
   - Compute base rate of vibration: `v = |ΔPrice| / |ΔTime|`.
3. **1×1 Ray Projection & 1/8 Harmonic Subdivisions**:
   - Project the `1×1` ray forward from the manual seed using candidate harmonic scales (e.g., `20, 25, 33.33, 37.5, 50, 100` and multiples of `0.125 × k`).
   - Evaluate 1/8 subdivisions (`1/8` through `8/8`) and multiples of `1/8`.
4. **Wick Touch & Fatal Breach Scoring ("Geometric R-Squared")**:
   - **Clean Wick Touch**: Candle wick touches within `±0.5%` tolerance of the projected ray without closing decisively against the trend.
   - **Fatal Breach**: A decisive candle close beyond the ray against the expected trend direction triggers a heavy breach penalty.
   - **Vibration Lock**: Rank candidate scales by `(clean touches − breach penalties)` and lock the highest-scoring non-breached scale into the chart (`VIBRATION_LOCKED`), updating the live top-right `1/8-inch (x, y)` corner readout box.

---

## 4. Non-Negotiable Drafting Guardrails

- **Origin**: Permanently fixed at `(0, 0)` in **Quadrant I** (`+x >= 0`, `+y >= 0`).
- **Price Floor**: Strictly non-negative (`>= 0`).
- **Framing**: `+10%` dynamic upper ceiling headroom above active highs, `20%` vertical viewport cushion below the `0` baseline, and symmetric vertical centering in Auto-Fit Y.
- **User Scale Control**: Custom `₹/sq` input locks the scale against unwanted Auto-Fit overwrites until explicitly toggled back.
