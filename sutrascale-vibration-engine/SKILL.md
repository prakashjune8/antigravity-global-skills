---
name: sutrascale-vibration-engine
description: Build and maintain the SutraScale algorithmic vibration verification module, manual (time, price) seed 1M->1W->1D drilldown, ±0.5% wick touch / fatal breach Geometric R-Squared scoring, custom ₹/sq scale locking, and live top-right 1/8-inch (x, y) corner readout for Indian market instruments (strictly excluding gold, silver, and bullion).
---

# SutraScale Vibration Engine & Manual Seed Architecture

Use this skill when implementing or upgrading algorithmic Gann vibration verification, manual seed anchoring, or custom scale locking on a squared drafting canvas.

## Core Architecture

1. **Manual `(time, price)` Seed Precision (`1M → 1W → 1D` Drilldown)**:
   - Never auto-override user-selected manual seeds (`lowestSeed`, `highestSeed`).
   - When aggregating `1D` candles into `1W` or `1M`, retain the exact underlying extreme date and price (`exactLowestDate`, `exactLowestPrice`, `exactHighestDate`, `exactHighestPrice`) so double-clicking or drilling down snaps to the exact turning day (`gridCol`) and price.
2. **Algorithmic Vibration Sweep & Geometric R-Squared Scoring**:
   - Compute initial speed `ΔPrice / ΔTime` from the manual seed (Bullish Low or Bearish High anchor).
   - Project the `1×1` ray forward across candidate Gann harmonics (`1/8` subdivisions, `0.125 × k` multiples, and harmonic ladders such as `20, 25, 33.33, 37.5, 50, 100`).
   - Count clean wick touches within `±0.5%` tolerance of the projected ray, apply heavy penalties for decisive-close fatal breaches against the expected trend, rank candidates, and allow locking the top non-breached scale (`VIBRATION_LOCKED`).
3. **Custom Scale Lock & Live `1/8-Inch (x, y)` Corner Box**:
   - Provide a numeric `₹/sq` input (Apply + Enter key) that sets `customScaleLocked = true` and `autoFitY = false` so Auto-Fit never overwrites a user-locked scale until explicitly re-enabled.
   - Display a compact, non-obstructive top-right `1/8-inch` base-unit card showing live `x` (time per square) and `y` (`₹` per square).
4. **Strict Guardrails**:
   - Indian markets only (NSE/BSE indices, Nifty 50 options, MCX energy & base metals) — **strictly excluding gold, silver, and bullion**.
   - Fixed `(0, 0)` origin in Quadrant I (`+x >= 0`, `+y >= 0`), non-negative prices (`>= 0`), `+10%` upper ceiling headroom, and `20%` bottom viewport cushion.
