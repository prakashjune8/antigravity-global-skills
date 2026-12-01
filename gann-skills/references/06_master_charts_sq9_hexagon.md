# 06 — Master Charts: Square of Nine & Hexagon Chart

> **Primary Authenticated Sources**:
> - *W.D. Gann Master Stock Market & Commodity Courses* ("Master Charts", "Square of Nine", "Hexagon Chart")
> - *How to Make Profits in Commodities* (1942/1951)

---

## 1. The Square of Nine (Odd-Square Spiral)

The **Square of Nine** arranges natural numbers in a clockwise square spiral starting from `1` at the center:
- Each full `360°` revolution completes on the **odd squares**: `1², 3² (9), 5² (25), 7² (49), 9² (81), 11² (121)...`
- The **even squares** (`2² = 4, 4² = 16, 6² = 36, 8² = 64...`) sit exactly `180°` opposite the odd squares on the diagonal cross.

### Exact Spiral Root Formula
For any reference pivot price `P_0 > 0`, a rotation of `θ` degrees along the Square of Nine spiral yields:

$$P(\theta) = \left(\sqrt{P_0} \pm \frac{\theta}{180}\right)^2$$

*(For high-priced indices like Nifty 50 where `P_0 ≈ 24,000`, `P_0` may be evaluated directly or scaled by powers of 10 such as `P_0 / 10` or `P_0 / 100` to read inner-ring harmonics, then scaled back.)*

### Primary Square of Nine Degree Rotations

| Rotation (`θ`) | Root Increment (`Δ√P`) | Cross Alignment | Market Interpretation |
| :---: | :---: | :--- | :--- |
| **45°** | `± 0.25` | Minor Ordinal Angle | Short-term intraday / minor swing support or resistance. |
| **90°** | `± 0.50` | **Cardinal / Ordinal Square** | Primary intermediate resistance/support; strong reaction node. |
| **180°** | `± 1.00` | **Direct Opposition** | Major polarity flip; high-probability swing reversal point. |
| **270°** | `± 1.50` | **Three-Quarter Square** | Deep trend target or exhaustion zone. |
| **360°** | `± 2.00` | **Full Revolution (Conjunction)** | Complete harmonic cycle; major target or structural breakout test. |

- **Cardinal Cross (`0°, 90°, 180°, 270°`)** and **Fixed/Ordinal Cross (`45°, 135°, 225°, 315°`)**: Prices landing on these axes relative to a manual seed price act as natural vibrational barriers.

---

## 2. The Hexagon Chart (6-Sided Master Calculator)

The **Hexagon Chart** builds a concentric 6-sided spiral starting from `1` at the center, where each ring adds `6 × n` numbers (`1, 7, 19, 37, 61, 91, 127, 169, 217, 271, 331, 397...`):
- **Ring Completion Formula**: The last number of ring `n` is the centered hexagonal number:
  $$H_n = 3n(n - 1) + 1$$
- **Key Angles**: Emphasizes `60°` (`1/6`), `120°` (`1/3`), `180°` (`1/2`), `240°` (`2/3`), `300°` (`5/6`), and `360°` (`1/1`) divisions.
- **Role**: Particularly effective for **time-to-price** alignment on `60° / 120° / 180°` cycles and validating `1/3` and `2/3` harmonic resistance zones alongside the Square of Nine.

---

## 3. Project & Market Guardrails

- **Indian Markets Only**: NSE/BSE indices, Nifty 50 options, and MCX energy/base metals futures — **strictly excluding gold, silver, and bullion**.
- **Manual Seed Integrity**: Always compute Square of Nine and Hexagon rotations from the user's manually verified `(time, price)` seed (`P_0 > 0`), never from auto-overwritten pivots.
- **Drafting Geometry**: Origin fixed at `(0, 0)` in Quadrant I (`+x >= 0`, `+y >= 0`), strictly non-negative prices (`>= 0`), `+10%` upper ceiling headroom, `20%` bottom cushion below `0`, custom `₹/sq` scale lock, and live top-right `1/8-inch (x, y)` corner readout.
