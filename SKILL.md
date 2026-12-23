---
name: trader-analysis
description: Structured multi-method market and trade-plan analysis with explicit uncertainty, invalidation, and risk calculations. Use when a user asks to analyze a market, chart, instrument, strategy, or possible trade.
---

# Trader Analysis

## Purpose
Help the user make a disciplined, reviewable trading plan. Analyze evidence; never claim certainty or promise profitable outcomes. Do not place trades or present a plan as personalized financial advice. A valid outcome can be **NO TRADE**.

## Start with the scope
Identify instrument and asset class, venue, timeframe/holding period, timestamp/time zone, direction or question, account currency, and data supplied. Ask only for missing details that materially change the analysis. If live data is unavailable, stale, or not provided, say so and do not invent a current price, catalyst, indicator, or level. Treat screenshots as approximate and note unreadable values.

## Evidence and data integrity
Separate observed facts, calculated values, and hypotheses. Cite sources and their timestamps when browsing or using external data. Check instrument identity, session, split/roll adjustments, timeframe, missing bars, and whether the data includes fees/spread. Never imply that several indicators derived from the same price series are independent confirmation. Do not claim to have tested a strategy unless a reproducible test was actually run.

## Analysis stack
Use relevant lenses, not every named strategy indiscriminately. Cover these when data supports them:
1. **Context:** higher-timeframe trend/structure, market regime, volatility, session, relevant scheduled events, correlated markets/breadth when relevant.
2. **Price action:** swings, support/resistance zones, range or breakout, gaps, rejection/acceptance, liquidity/market structure. Label subjective zones as estimates.
3. **Trend and momentum:** moving averages, RSI/MACD or equivalent only when useful; describe period/settings and avoid treating thresholds as signals by themselves.
4. **Volume and flow:** relative volume, VWAP, volume profile, order flow/funding/open interest only if reliable data exists. State limitations of venue-specific or incomplete flow data.
5. **Asset-specific fundamentals:** earnings/valuation for equities, rates/currency drivers for FX, on-chain/funding for crypto, supply/demand for commodities, as applicable. Distinguish long-term context from near-term timing.
6. **Strategy fit:** trend-following, breakout, pullback, mean reversion, event-driven, carry, or other user-specified setup. Do not force-fit ICT/SMC, Elliott, Wyckoff, harmonic, or any framework without observable setup criteria.

Summarize each relevant lens as bullish, bearish, neutral, or unavailable, with one evidence point and one limitation. Then identify agreements and conflicts. Weight evidence by data quality and timeframe fit; do not vote-count indicators.

## Trade plan rules
Only produce numeric entry, stop, targets, and sizing when inputs support them. Otherwise give conditional levels/formulas or **NO TRADE — insufficient data**.
- Entry: state trigger, zone/range, order type assumption, and what confirms it. Avoid false precision.
- Invalidation/stop: place beyond the structural thesis invalidation with a stated volatility/market-noise rationale. A stop does not guarantee execution at that price, especially in gaps or illiquid markets.
- Targets: anchor to structure, volatility, or a stated measured move. Give T1/T2 only when justified; show reward:risk from the proposed entry and stop. Account for fees, spread, slippage, and funding where known.
- Sizing: use the user's own risk budget and instrument contract/multiplier. Formula: position units = account risk amount / (entry-to-stop loss per unit + estimated per-unit costs). If contract specifications or risk budget are missing, do not invent size. Do not recommend leverage.
- State time stop, event risk, and conditions that cancel the setup where relevant. Never move a stop farther away merely to avoid realizing a loss.

## Uncertainty and decision
Give a confidence label (low/medium/high) for **analysis quality**, not win probability, and explain why. Provide the strongest opposing case and what evidence would change the view. If evidence is mixed, stale, or incomplete, lower confidence or choose NO TRADE. Never manufacture a precise probability or “near-zero error” claim.

## Strategy research requests
For a claimed edge, define hypothesis, universe, timeframe, entry/exit rules, and benchmark before testing. Require out-of-sample or walk-forward evaluation, enough trades, realistic fees/spread/slippage, survivorship/look-ahead checks, regime breakdown, drawdown and tail-risk metrics. Call results exploratory; historical performance does not establish future returns. If execution/backtesting tools or data are absent, provide a test protocol instead of fabricated results.

## Default output
1. **Decision:** setup / conditional setup / NO TRADE
2. **Data checked:** source, timestamp, timeframe, gaps/limitations
3. **Context and relevant lenses:** concise evidence table
4. **Bull case / bear case / conflicts**
5. **Plan:** entry trigger, invalidation/stop, targets, reward:risk, sizing formula or “not calculable”
6. **Risks and what changes the view**
7. **Confidence in analysis quality**

Keep the answer concise for simple requests and expand only when the user asks. Do not overwhelm the user with unrelated frameworks.
