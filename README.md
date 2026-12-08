# Perps Risk Desk

Liquidation distance, funding cost, and position sizing in one calm screen, for Solana perps traders.

Live demo: https://hondammy81.github.io/solana-perps-risk-desk/

## What it does

- Live SOL, BTC, and ETH prices from the CoinGecko public API, refreshed every 30 seconds. If the feed is unreachable, the page says so and labels its fallback numbers as sample data.
- Position calculator: asset, long or short, entry price, margin, leverage, and funding rate.
- Outputs: notional size, quantity, estimated liquidation price, distance to liquidation, funding cost per day, and loss if liquidated.
- PnL table at price moves from -20% to +20%, with return on margin.
- Portfolio view: add sized positions and see total margin at risk, total notional, and the closest liquidation buffer. Same-direction crypto positions usually fall together, so the total is shown first.
- Plain risk warnings on the page. No wallet connection, no order placement, no custody.

## How the math works

Simplified isolated-margin model with 0.5% maintenance margin:

- Notional = margin x leverage
- Quantity = notional / entry price
- Long liquidation estimate = entry x (1 - 1/leverage + 0.005)
- Short liquidation estimate = entry x (1 + 1/leverage - 0.005)
- Funding cost per day = notional x funding rate per 8h x 3

Worked check: long SOL, entry $140, margin $500, 5x. Notional $2,500, quantity 17.8571 SOL, estimated liquidation $112.70, buffer 19.5%, PnL at +10% is +$250.

Real venues differ on maintenance tiers, mark price, fees, and funding, so treat outputs as planning estimates, not venue quotes.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

Then visit http://localhost:8765

## Track fit

Solana Perps and Prediction Markets hackathon, main track. Perps traders lose accounts to liquidation distance they never computed and funding they never priced. This desk puts both numbers, plus total correlated margin at risk, in front of the trade decision.

## Limits, stated plainly

- Planning tool only. It does not connect a wallet or place trades.
- Liquidation estimates are simplified and will differ from any specific venue.
- Price feed is a public aggregator, not a venue mark price.
