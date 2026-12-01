# 04 — Mechanical Swing Charts & Form Reading

> **Primary Authenticated Sources**:
> - *The Truth of the Stock Tape* (1923)
> - *45 Years in Wall Street* (1949, "New Stock Trend Detector" & Swing Rules)
> - *How to Make Profits in Commodities* (1942/1951, "Form Reading & Trend Indicators")

---

## 1. Mechanical Gann Swing Chart Construction

Gann eliminated subjectivity from trend detection by plotting **mechanical swing lines** across three nested hierarchies:

### A. Minor Trend (1-Bar / 2-Bar Swing)
- **Upswing**: Draw the swing line upward to each consecutive **higher High**.
- **Downswing**: Turn the swing line downward when price makes a **lower Low** (for 1-bar swing) or **2 consecutive lower Lows** (for 2-bar swing).
- **Outside Bar**: If a single bar makes both a higher High and lower Low, follow the sequence of the prior trend unless a decisive close reverses it.
- **Inside Bar**: Ignore for swing turns; an inside bar represents contraction/coiling.

### B. Intermediate Trend (3-Bar Swing / 3-Day Rule)
- **Gann's 3-Day Chart**: The trend turns **up** after **3 consecutive higher highs** (or breaking above the prior 3-day swing top); it turns **down** after **3 consecutive lower lows** (or breaking below the prior 3-day swing bottom).
- On Weekly charts, the same logic defines intermediate multi-week swings.

### C. Major Trend (Weekly & Monthly Swing Structure)
- Defined by breaks of **major multi-week / multi-month swing highs and lows**.
- **Main Trend Rule**: Trade strictly in the direction of the **Major Trend**; use Minor and Intermediate swings only to time entries after counter-trend reactions end.

---

## 2. Gann's Core Form Reading Rules

1. **Double & Triple Tops / Bottoms**:
   - **First or Second Test**: Double tops/bottoms frequently hold and produce sharp reversals.
   - **Fourth Time Rule (Breakout Rule)**: *"The fourth time a market reaches the same price level, it almost always breaks through."* Never blindly fade a 4th test of major resistance or support.
2. **Overbalancing of Price and Time (First Change-in-Trend Signal)**:
   - **Price Overbalance**: In an uptrend, when a corrective decline exceeds the **largest prior decline** in points (`₹`), the trend has overbalanced in price — warning of a trend reversal.
   - **Time Overbalance**: When a corrective decline lasts **longer in time** (days/weeks) than the longest prior pullback in the bull run, time has overbalanced — confirming a change in trend.
3. **Section / Wave Count (3 to 4 Sections)**:
   - Major bull or bear campaigns typically unfold in **3 or 4 distinct sections (waves)** separated by corrective reactions.
   - The final section (3rd or 4th wave) often shows rapid, high-volume climax movement before reversing sharply.
4. **Signal Day / Key Reversal Bar**:
   - After an extended move, a bar that makes a new extreme High (or Low) and then **closes below the prior bar's close (or below its own midpoint)** marks a high-probability turning day.

---

## 3. Integration with SutraScale & Drafting Desk

- **1M → 1W → 1D Seed Drilldown**: Identify the Major Swing on `1M` or `1W`, then drill down to `1D` to capture the exact turning candle's date and price as a manual seed (zero auto-seed overrides).
- **Market Scope**: NSE/BSE indices, Nifty 50 options, MCX energy & base metals futures — **strictly excluding gold, silver, and bullion**.
- **Chart Guardrails**: Origin fixed at `(0, 0)` in Quadrant I (`+x >= 0`, `+y >= 0`), prices `>= 0`, `+10%` upper ceiling, `20%` bottom cushion, custom `₹/sq` input, and top-right `1/8-inch (x, y)` readout.
