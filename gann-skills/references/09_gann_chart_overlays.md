# 09 — Gann Chart Overlays: Normalized Grids, Swings, Multi-Timeframe & Time-Cycle Markers

> **Primary Basis**: W.D. Gann Master Stock Market & Commodity Courses (*The Basis of My Forecasting Method*, *45 Years in Wall Street*, *How to Make Profits in Commodities*) combined with SutraScale Quadrant I drafting craft.

---

## 1. Core Overlay Types

A Gann chart is most effective when overlays remain **modular, cleanly layered, and individually toggleable** rather than stacked all at once.

### A. Normalized Price-Time Scale Overlays
- **True Squared Isotropic Grid**: Every `1/8-inch` square (`baseUnit`) represents a fixed `1:1` physical pixel ratio (`dx == dy`), where `x` = 1 active time bar (`1D`, `1W`, `1M`, etc.) and `y` = active `pricePerUnit` (`₹/sq`).
- **Scale Normalization**:
  - When **Auto-Fit Y** is active, the scale snaps cleanly to Gann harmonic ladders while centering active candles symmetrically (~65% vertical occupancy, balanced top/bottom breathing room).
  - When a **Custom `₹/sq` Scale** or **SutraScale Vibration Scale** is locked, the normalized grid stays frozen against unwanted auto-scale overwrites so every `1*1` (45°), steep (`2*1`–`8*1`), and slow (`1*2`–`1*8`) overlay keeps its exact geometric slope.
- **Corner `(x, y)` Verification**: Always display the compact, non-obstructive top-right `1/8-inch (x, y)` corner readout box so the active normalization ratio is visible at a glance.

### B. Mechanical Swing Overlays Over Candlesticks
- **Hybrid Candle + Swing Layering**: Plot mechanical Gann swing lines directly over Japanese candlesticks (`HYBRID_CANDLE_SWING` or standalone `SWING_STEP`) using muted crimson drafting ink so candle bodies and wicks remain sharp and legible.
- **Three Swing Hierarchies**:
  1. **Minor Swing (1-Bar / 2-Bar)**: Captures short-term rhythm and immediate reaction pivots.
  2. **Intermediate Swing (3-Bar / 3-Day Rule)**: Filters daily noise and exposes true swing-high / swing-low turning structure.
  3. **Major Swing (Weekly / Monthly)**: Defines the dominant trend direction and price/time overbalance thresholds.
- **Role**: Swing overlays visually confirm whether a reaction has broken prior swing structure or overbalanced prior pullbacks in price or time.

### C. Multi-Timeframe Context (`1M → 1W → 1D` Turning-Point Drilldown)
- **Top-Down Structural Context**: Macro pivots identified on Monthly (`1M`) and Weekly (`1W`) charts anchor major support/resistance zones, range eighths/thirds, and long-term angles.
- **Exact Underlying 1D Precision**: Higher-timeframe bars (`1M`/`1W`) retain exact underlying `1D` extreme coordinates (`exactLowestDate`, `exactLowestPrice`, `exactHighestDate`, `exactHighestPrice`) so drilling down to `1D` lands on the exact turning day (`gridCol`) and price.
- **Zero Auto-Seed Overrides**: Multi-timeframe overlays provide visual context only; manual `(time, price)` Lowest and Highest seeds remain strictly user-controlled and are never silently overwritten.

### D. Time-Cycle & Anniversary Markers
- **Harmonic Cycle Vertical Markers**: Plot subtle vertical dashed markers forward from a manually anchored major High or Low at classical Gann time intervals:
  - **Solar / Circle Divisions**: `30, 45, 60, 90, 120, 144, 180, 270, 360` calendar days (`±2` trading days snapped to active NSE/MCX IST sessions).
  - **Seasonal Dates**: Equinoxes (`Mar 20–21`, `Sep 22–23`), Solstices (`Jun 21–22`, `Dec 21–22`), and Cross-Quarters (`Feb 4–5`, `May 5–6`, `Aug 5–8`, `Nov 7–8`).
  - **Anniversary Dates**: `1, 2, 3, 5, 10, 20`-year anniversaries of historic highs and lows.
- **Probability & Confirmation Discipline (Never Guarantees)**:
  - Treat all time-cycle and anniversary markers strictly as **alert windows and probability/confirmation frameworks — never as guaranteed reversal dates**.
  - Always require **price confirmation** (e.g., mechanical swing turn, `±0.5%` angle/ray touch or break, or reversal bar close) before acting on a time-cycle node.

---

## 2. Clean Overlay Hygiene & Project Guardrails

1. **Per-Layer Visibility & Opacity Toggles**:
   - Every overlay group (grid, volume bars, mechanical swings, individual custom angles `8*1`–`1*8`, vibration ray, ceiling line, time-cycle markers) must support independent **Show/Hide** and clean opacity/contrast hierarchy so the drafting desk never becomes cluttered.
   - Floating HUDs (`1/8-inch (x, y)` corner box, selection pill, seed HUD) must stay compact and never block active candles or rays.
2. **Strict Quadrant I & Non-Negative Floor**:
   - Origin permanently fixed at `(0, 0)` in **Quadrant I** (`+x >= 0`, `+y >= 0`).
   - Strictly non-negative prices (`>= 0`); downward overlays clamp cleanly at `₹0` on the baseline.
   - Preserve `+10%` dynamic upper ceiling headroom above active highs and the `20%` bottom viewport cushion below the `0` baseline.
3. **Zero Auto-Seed Overrides**:
   - Toggling, editing, or deleting overlays must never alter or overwrite the user's locked manual `(time, price)` seeds.
4. **Indian Market Scope (Strict Bullion Exclusion)**:
   - Apply strictly to **NSE/BSE indices**, **Nifty 50 options**, **MCX energy futures** (Crude Oil, Natural Gas), and **MCX base metals futures** (Copper, Zinc, Aluminium, Lead).
   - **Absolute Exclusion**: Strictly exclude **gold, silver, and all bullion instruments** across all overlays, datasets, and studies.
