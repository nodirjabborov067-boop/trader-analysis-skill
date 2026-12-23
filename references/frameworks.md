# Framework coverage map

This skill uses a relevance filter rather than combining every strategy into one signal.

| Family | Examples | Use when | Common limitation |
|---|---|---|---|
| Trend | swing structure, moving averages, trend following | Directional regime is visible at the chosen horizon | Lag and whipsaw in ranges |
| Breakout | range break, volatility expansion, opening range | A defined boundary and confirmation rule exist | False breaks and slippage |
| Mean reversion | range edges, VWAP deviation, statistical spread | A stable range or tested relationship is supported | Can fail sharply when regime changes |
| Price action / structure | support-resistance, acceptance/rejection, liquidity | Levels can be identified from provided bars | Interpretation is partly subjective |
| Volume / flow | relative volume, profile, order flow, funding/OI | Source coverage and venue are known | Fragmented or venue-specific data |
| Macro / fundamental | rates, earnings, supply-demand, valuation | Relevant to instrument and holding period | Often weak for precise entry timing |
| Pattern frameworks | Elliott, harmonic, Wyckoff, ICT/SMC | User asks for it or objective criteria are supplied | Flexible labeling can create hindsight bias |
| Quantitative | statistical signals, factor/relative value | Data and explicit rules can be tested | Overfitting, costs, and changing regimes |

Confluence should be counted by independent evidence sources, not by the number of indicators. Multiple indicators calculated from the same candles are correlated evidence.
