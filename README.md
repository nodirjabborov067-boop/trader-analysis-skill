# Trader Analysis Skill

A portable AI-agent skill for structured market analysis and conditional trade planning. It combines relevant technical, price-action, volume/flow, macro, and asset-specific lenses while making data limits and conflicting evidence explicit.

It does **not** promise accurate predictions, automatic execution, or risk-free entries. It can return **NO TRADE** when data or setup quality is insufficient.

## Install
Copy `trader-analysis-skill/` into the skills directory supported by your AI agent. The skill follows the common `SKILL.md` format; exact discovery paths differ by product.

## Example prompts
- Analyze this chart for a 4-hour swing setup. Here is the ticker and timestamp…
- Review this proposed entry and stop. Show the assumptions and reward:risk.
- Create a backtest protocol for this strategy and list look-ahead risks.

## Scope
The skill instructs the agent to use fresh, attributable data when available. Without reliable market data or required contract details, it must state what is missing instead of inventing levels or position size.
