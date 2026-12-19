# Futures Trading Indicators (Pine Script)

TradingView indicators I built for trading E-mini and Micro Nasdaq (NQ/MNQ) and S&P 500 (ES/MES) futures on intraday charts. Both indicators turn discretionary order-flow concepts into explicit, rule-based signals with predefined stops and targets.

## Indicators

### `indicators/smt_structure_es_nq.pine` (Pine v6)
SMT divergence between ES and NQ combined with market structure:
- Detects **SMT divergence**: one index takes a prior swing high/low while the other fails to
- Marks **BOS / MSS** (break of structure / market structure shift), **order blocks** and **fair value gaps**
- **Four-factor confluence score** (higher-timeframe bias, MSS vs. BOS, OB/FVG overlap, quick rejection) gates every entry
- Filters: liquidity sweep + reclaim, non-repainting HTF bias, NY session windows, rolling ES/NQ return correlation
- Breakout or retest entry modes, stop beyond the SMT swing, 1R/2R/3R targets drawn on the chart
- Alert conditions for setups and entries, ready to drive webhook automation

### `indicators/ict_sweep_mss_fvg_nq.pine` (Pine v5)
Liquidity sweep → market structure shift → fair value gap entry model:
- Tracks a memory of recent swing highs/lows plus the previous day's high/low as liquidity
- Arms a setup when liquidity is raided inside session killzones, confirms on an MSS, and enters on the FVG retrace
- Configurable R-multiple target, stop buffer, max-risk filter and daily-open bias
- On-chart stats table (trades, win rate, net R, average R) for quick evaluation

## Usage
1. Open TradingView's Pine Editor, paste a script and click **Add to chart**.
2. Use on 1–15 minute ES/NQ (or MES/MNQ) charts.
3. Create alerts from the indicator's alert conditions to get notified or to send webhooks.

*Educational project. Not investment advice; signals are not a guarantee of results.*
