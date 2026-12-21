# Crypto Impact Desk v2.6 — Enlarged BTC Chart, Synchronized 4-Pane Microstructure Stack & 5-Gate Attribution

Zero-lookahead, GitHub Pages-ready quantitative BTC & crypto terminal featuring:

1. **Enlarged Full-Width Candlestick / Heikin Ashi Chart (`465px` + `⛶ Fullscreen`):**
   - **9 Causal Technical Indicators:** `Kalman` Fair Value, `EMA 20`, `EMA 50`, `EMA 200`, Session `VWAP`, `BB (20,2)`, `Volume`, `SMC / HH-LL` (`BSL / SSL` liquidity), and `Key Levels`.
   - **Interactive Drawing Tools Dock:** Cursor, Edit/Move handles, Trendline, Extended Ray, Horizontal Line, Forward Ray, Fibonacci Retracement (`0.5–0.618` Golden Zone), SMC Zone Box (`50%` CE midline), Long/Short R:R Position tools, Measure Ruler, Magnet Snap, Tool Lock, Color Picker, Undo (`Ctrl+Z`), and Clear.
2. **Synchronized 4-Pane Microstructure Stack (Directly Beneath Main Chart):**
   - Locked horizontally bar-for-bar with the main candlestick chart's pan/zoom and two-way hover crosshair, with `⇕ Drag Size` vertical resizing:
     - **Pane 1 · Volume (`VOL`):** USD Volume curve, exact Taker `Buy %`, dashed `SMA20`, and `RVOL` surge highlight columns + peak dots.
     - **Pane 2 · Spot vs Perp CVD:** Window-anchored `$ USD` Spot CVD (Orange) vs Perpetual CVD (Blue), 6-bar rolling net deltas (`SPOT 6B` / `PERP 6B`), and live right-axis callout pills (`S +$...` / `P -$...`).
     - **Pane 3 · Open Interest (`OI`):** Multi-color 4-Quadrant OI curve (Green = Long Build, Red = Short Build, Gold = Unwind/Covering) + dashed `SMA20` and 6-bar `ΔOI`.
     - **Pane 4 · Funding Rate (`FUNDING`):** 8H Funding trajectory against `+0.0100%` neutral baseline + unclamped `Implied` carry readout.
3. **Spot vs Derivatives 5-Gate Attribution Engine:**
   - Computes a composite `-100` to `+100` score and `% Spot` contribution share across 5 causal gates (`Volume & RVOL`, `Spot vs Perp CVD`, `Open Interest × Price`, `Funding & Implied Carry`, `Session VWAP & Kalman Fair Value`), flagging short-trap / long-squeeze setups automatically.
4. **Top 3 Exchange Modes (`BINANCE` · `ALL` · `COINBASE`) + Separate BTC Live Price Line Chart + Numbered 1–5 Panels.**

## Local Run
```bash
python -m http.server 8080 --directory docs
```
Open `http://localhost:8080` in Chrome or Edge.
