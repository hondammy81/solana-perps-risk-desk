# Solana submission draft, ready to paste

Project name: Perps Risk Desk

One line: Liquidation distance, funding cost, and position sizing in one calm screen, so Solana perps traders see the risk number before the trade.

## Description

Perps traders usually meet their liquidation price by getting liquidated. The number was computable before entry, but venue interfaces bury it behind order tickets, and funding cost is rarely shown as a daily dollar bleed next to position size.

Perps Risk Desk is a single-screen risk planner. It pulls live SOL, BTC, and ETH prices from the CoinGecko public API, refreshing every 30 seconds, and labels fallback numbers as sample data if the feed is unreachable. The trader picks asset, side, entry, margin, leverage, and funding rate. The desk returns notional size, quantity, estimated liquidation price, distance to liquidation with a visual buffer, funding cost per day, and loss if liquidated. A PnL table shows outcomes from -20% to +20% moves with return on margin. Positions can be added to a portfolio view that leads with total margin at risk and the closest liquidation buffer, because same-direction crypto positions usually fall together and are effectively one bet.

The model is a simplified isolated-margin estimate with 0.5% maintenance margin, and the page says so. It connects no wallet, places no trades, and holds no custody. It is a planning tool that makes the two numbers that kill perps accounts, liquidation distance and funding bleed, impossible to skip.

## Links to paste

- Demo: https://hondammy81.github.io/solana-perps-risk-desk/
- GitHub: https://github.com/hondammy81/solana-perps-risk-desk

## Honest limits

Liquidation estimates differ from any specific venue, which sets its own maintenance tiers and mark price. The price feed is a public aggregator, not a venue mark price. No users or volume are claimed.
