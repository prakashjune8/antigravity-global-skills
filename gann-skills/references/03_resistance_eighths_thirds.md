# 03 — Resistance Levels: Rule of Eighths & Rule of Thirds

> **Primary Authenticated Sources**:
> - *The Truth of the Stock Tape* (1923)
> - *How to Make Profits in Commodities* (1942/1951, "Resistance Levels")
> - *45 Years in Wall Street* (1949)
> - *W.D. Gann Master Stock Market Course*

---

## 1. The Rule of Eighths (`1/8` to `8/8`)

W.D. Gann divided every significant market range (`Range = High − Low`, as well as absolute price from `0` to `High`) into **8 equal parts** (corresponding directly to the `8×8` subdivisions of K&E drafting paper):

| Division | Decimal (`0.125 × k`) | Percentage | Significance in Gann Theory |
| :---: | :---: | :---: | :--- |
| **1/8** | `0.125` | `12.5%` | Minor initial support/resistance; strong-trend shallow pullback. |
| **2/8 (1/4)** | `0.250` | `25.0%` | Important quarter-range reaction level. |
| **3/8** | `0.375` | `37.5%` | Key retracement zone in trending markets; major harmonic multiplier (`37.5`). |
| **4/8 (1/2)** | `0.500` | `50.0%` | **The Gravity Center (Most Important Balance Point)**. Holding above 50% signals bull strength; breaking below signals bear control. |
| **5/8** | `0.625` | `62.5%` | Deep secondary resistance/support beyond midpoint. |
| **6/8 (3/4)** | `0.750` | `75.0%` | Critical three-quarter retracement; last major defense before full retest. |
| **7/8** | `0.875` | `87.5%` | Extreme exhaustion zone near prior high/low; high probability of double top/bottom. |
| **8/8 (1/1)** | `1.000` | `100.0%` | Full range completion (`High` or `Low`). |

### Multiples Beyond `8/8` (`0.125 × k`, `k > 8`)
When price breaks out above a major range (`> 100%`), Gann extended the exact same `0.125 × k` ladder upward:
- `9/8` (`112.5%`), `10/8` (`125%`), `12/8` (`150%`), `14/8` (`175%`), `16/8` (`200%` — doubling of range/base).

---

## 2. The Rule of Thirds (`1/3` and `2/3`)

Alongside the eighths, Gann always checked the **three-part division** of any major range:
- **1/3 (`33.33%`)**: Primary shallow-to-moderate reaction zone (`33.33` harmonic).
- **2/3 (`66.67%`)**: Deep reaction zone (`66.67` harmonic).
- **Confluence Rule**: When a `1/3` (`33.33%`) or `2/3` (`66.67%`) level aligns closely with a `3/8` (`37.5%`) or `5/8` (`62.5%`) level — or with a `1×1` / `1×2` Gann angle — the zone becomes a high-conviction turning cluster.

---

## 3. Priority Hierarchy of Resistance Levels

Gann ranked resistance strength in descending order:
1. **50% of the All-Time / Major Historical Range** (highest gravity).
2. **50% of the Last Completed Major Swing** (active equilibrium).
3. **Quarter Points (`25%`, `75%`) and Thirds (`33.33%`, `66.67%`)**.
4. **Eighths (`12.5%`, `37.5%`, `62.5%`, `87.5%`)** and **Natural Price Base Divisions** (divisions of `100`, `1000`, `10000` in `₹`).

---

## 4. Organized 5-Category Gann Harmonic Scale Taxonomy (`₹/sq`)

For consistent scaling across the **Scaling Menu**, **SutraScale Harmonic Sweep**, and squared drafting grids on Indian markets:

| Category | Exact Harmonic Scales (`₹/sq`) | Primary Application |
| :--- | :--- | :--- |
| **1. Divisions of 100** | Eighths: `12.5 (1/8)`, `25 (2/8)`, `37.5 (3/8)`, `50 (4/8)`, `62.5 (5/8)`, `75 (6/8)`, `87.5 (7/8)`, `100 (8/8)` · Thirds: `33.3333 (1/3)`, `66.6667 (2/3)` | Core Gann base-100 harmonic scales for Nifty 50 and major index swings. |
| **2. Fine Fractions (`1/16` & `1/32`)** | `3.125 (1/32 of 100)`, `6.25 (1/16 of 100)`, `9.375 (3/32)`, `18.75 (3/16)` | Intraday charts, lower-priced equities, and tight MCX energy/base-metal ranges. |
| **3. Round Steps** | `10`, `20` | Clean decimal scaling for broad index and commodity comparisons. |
| **4. Square Numbers (`n²`)** | `4 (2²)`, `9 (3²)`, `16 (4²)`, `25 (5²)`, `36 (6²)`, `49 (7²)`, `64 (8²)`, `81 (9²)`, `100 (10²)`, `121 (11²)`, `144 (12²)` + custom `n²` | Natural square-root vibration resonance aligned with Square of Nine & Master Square of 144. |
| **5. Custom `₹/sq` Scales** | Direct positive numeric input (up to 4-decimal precision) with explicit lock | Bespoke instrument calibration locked against Auto-Fit Y overwrites until toggled back. |

---

## 5. Application & Guardrails

- **Indian Markets Only**: NSE/BSE indices, Nifty 50 options, MCX energy & base metals futures — **strictly excluding gold, silver, and bullion**.
- **Quadrant I & Non-Negative Floor**: All range calculations remain strictly non-negative (`Low >= 0`, origin fixed at `(0, 0)`), with `+10%` upper ceiling headroom above active highs, `20%` bottom cushion below `0`, top-right `1/8-inch (x, y)` corner readout, and untouched manual `(time, price)` seeds (`1M → 1W → 1D` drilldown).
- **SutraScale Integration**: All 5 categories (Divisions of 100, Fine Fractions, Round Steps, Square Numbers, and Custom Scales) are swept and rank-scored directly in `SutraScaleEngine.ts`.
