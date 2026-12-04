---
name: gann-skills
description: Authenticated W.D. Gann primary-source methodology library (1909 Ticker Interview, Truth of the Stock Tape, How to Make Profits in Commodities, 45 Years in Wall Street, Master Stock & Commodity Courses) combined with SutraScale Indian-market guardrails (strictly excluding gold, silver, and bullion) and Quadrant I drafting rules.
version: "2026.12"
updated: "2026-12-04"
---

# Authenticated W.D. Gann Skills & SutraScale Reference Library

This skill consolidates primary, authenticated W.D. Gann methodologies for Indian financial markets and the **W.D. Gann Drafting Desk / SutraScale** architecture.

---

## Mandatory Project & Market Guardrails

1. **Market Scope (Strict Bullion Exclusion)**:
   - Permitted: **NSE/BSE indices**, **Nifty 50 options**, **MCX energy futures** (Crude Oil, Natural Gas), and **MCX base metals futures** (Copper, Zinc, Aluminium, Lead).
   - **Absolute Exclusion**: Strictly exclude **gold, silver, and all bullion instruments** across all analysis, calculations, backtests, and UI displays.
2. **Drafting Geometry & Viewport Guardrails**:
   - **Origin**: Permanently fixed at `(0, 0)` in **Quadrant I** (`+x >= 0`, `+y >= 0`).
   - **Price Floor**: Strictly non-negative (`>= 0`).
   - **Framing**: Preserve `+10%` dynamic upper ceiling headroom above active highs, `20%` bottom viewport cushion below the `0` baseline, symmetric vertical centering in Auto-Fit Y, custom `₹/sq` scale input lock, and the live top-right `1/8-inch (x, y)` corner readout box.
   - **Manual Seeds**: Strictly user-controlled `(time, price)` seeds with `1M → 1W → 1D` drilldown precision and **zero automatic seed overrides**.
3. **Auto-Save Rule (Continuous Gann Knowledge Expansion)**:
   - Whenever a new authenticated W.D. Gann skill, rule, or formula is learned or verified in any future session, **automatically save it** as a structured markdown file inside `~/.gemini/config/skills/gann-skills/references/`, update the Reference Index below in `SKILL.md`, and mirror it to `D:\ANTIGRAVITY PROJECT FOLDER\AI SKILLS\GLOBAL_SKILL_LIBRARY\gann-skills\`.

---

## Authenticated Reference Index

Read the specific reference file(s) below as needed for the task at hand:

| # | Reference File | Core Topics Covered |
| :-: | :--- | :--- |
| 01 | `references/01_law_of_vibration_angles.md` | Law of Vibration (1909), true squared charts, `1×1 (45°)`, `2×1`, `1×2`, `1×4`, `1×8` angles, plus SutraScale rules (manual seeds, `1M→1W→1D` drilldown, `ΔPrice/ΔTime`, `±0.5%` wick touches, fatal breach penalties, Geometric R-Squared scoring). |
| 02 | `references/02_squaring_price_and_time.md` | Squaring price units with time units: base price to time, prior swing range to time, and prior time duration to next price range. |
| 03 | `references/03_resistance_eighths_thirds.md` | Rule of Eighths (`1/8` through `8/8`, `50%` gravity balance), extended multiples (`0.125 × k`), and Rule of Thirds (`1/3` and `2/3`). |
| 04 | `references/04_swing_charts_form_reading.md` | Mechanical Gann swing charts (Major, Intermediate 3-bar, Minor trends), overbalancing of price/time, 4th-time breakout rule, and wave/section counts. |
| 05 | `references/05_time_cycles_seasonal.md` | `360°` / `365`-day seasonal divisions (`30, 45, 60, 90, 144, 180, 270, 360` days), equinox/solstice dates, major high/low anniversaries, and `5/10/20`-year cycles. |
| 06 | `references/06_master_charts_sq9_hexagon.md` | Square of Nine spiral root degree rotations (`45°, 90°, 180°, 270°, 360°`) and Hexagon Chart (`60°/120°/180°`) principles. |
| 07 | `references/07_risk_and_money_management.md` | Gann's strict stop-loss rule, zero averaging of losses, capital division & risk sizing, trailing profit protection, and trend-following discipline. |
| 08 | `references/08_custom_angles_smart_latch.md` | Full 15-angle custom Gann drawing (`8*1..2*1` Steep, `1*1` Balance, `1*2..1*8` Slow + custom `P*T`, Buy/Sell, fixed 15-color palette), any-candle Weak Magnet (`20px`) nearest High/Low latch, `Ctrl` free-point bypass, live ghost preview, and per-angle coordinate editing. |
| 09 | `references/09_gann_chart_overlays.md` | Gann chart overlays: normalized price-time grids, mechanical swing overlays over candles, multi-timeframe (`1M→1W→1D`) turning-point context, time-cycle/anniversary markers (as probability frameworks), and per-layer clutter-free visibility rules. |
| 10 | `references/10_gann_master_rules_28_checklist.md` | W.D. Gann Master Trading Rules (24/28 Rules), Volume confirmation, Lost-Motion tolerance (`±0.5%` / `±1–2d`), Overbalancing of Price & Time, 4th-Time Breakout, and Capital Protection discipline. |
| 11 | `references/11_gann_transparent_overlay_sheet.md` | Gann Transparent Overlay Sheets: General standard sheets (Square of 52, 90, 144, Circle of 360) AND Custom user-defined transparent sheets (custom price/time spans, 8ths/12ths/16ths subdivisions, selectable 1*1..8*1 / 1*2..1*8 rays, saved presets, 15%–60% opacity, 2026 UI blueprint). |
| 12 | `references/12_time_cycles_seasonal_anniversaries.md` | Gann Time-Cycle Durations (`7, 9, 11, 13, 18, 22, 27, 30, 33, 45, 52, 60, 90` short-term + `120, 144, 180, 270, 360` & `7/10/20/30/49-50/60`-yr cycles), Seasonal Change Dates (`Mar 21, Jun 21-22, Sep 23, Dec 21-22`, `Feb 5, May 6, Aug 8, Nov 8`, Early-Jan rule), `365`-day Anniversary echoes, and clutter-free `T+no` + Calendar Day X-axis rules. |
