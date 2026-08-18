# Polymarket Backtest: Replay the Market. Prove Your Edge.

[Live](https://polymarketbacktest.com/)

Polymarket Backtest is here to power your prediction market trading strategies. By providing high-resolution tick-by-tick order book snapshots and historical crypto Up/Down market data, it gives quants and algorithmic traders the exact tape they need to simulate realistic fills and prove their edge.

## Table of Contents
- [Introduction](https://github.com/rmgoktas/polymarket-backtest#introduction)
- [Features](https://github.com/rmgoktas/polymarket-backtest#features)
- [Tech Stack](https://github.com/rmgoktas/polymarket-backtest#tech-stack)

## Introduction
Polymarket Backtest is a quantitative data platform designed to streamline and optimize prediction market research. It continuously records, normalizes, and indexes high-resolution 200ms order book snapshots across crypto Up/Down binary contracts—eliminating look-ahead bias and providing realistic slippage modeling for automated trading systems.

## Features

### For Quants & Traders
- **Point-in-Time Accuracy:** Preserves raw exchange timestamps for deterministic backtesting and replay.
- **5-Level Order Book Depth:** Records multi-tier bids, asks, and volume depths to simulate realistic fills.
- **Multi-Asset Coverage:** Normalized data schema across BTC, ETH, SOL, and XRP markets.
- **Realistic Execution:** Accounts for spread-crossing costs, order queue positions, and liquidity gaps.

### Developer & API First
- **High-Performance REST API:** Query snapshots and market history with fast cursor pagination.
- **Direct CSV & JSON Exports:** Instant export for Python, Pandas, Polars, and quantitative research pipelines.
- **Live Key Generation:** Instant API access with transparent rate limits and comprehensive documentation.

## Tech Stack
- **Frontend:** Next.js (App Router), React, Tailwind CSS
- **Backend:** Go (Golang) REST API
- **Database:** Supabase (PostgreSQL)
- **Auth & Billing:** Supabase Auth, Polar.sh
- **Deployment:** Docker Compose

## API Quickstart
Fetch the latest historical snapshots in Python in seconds:
```python
import requests
import pandas as pd
API_KEY = "pmb_live_your_api_key"
BASE_URL = "https://polymarketbacktest.com/api/v1"
headers = {"Authorization": f"Bearer {API_KEY}"}
params = {"limit": 1000}
response = requests.get(f"{BASE_URL}/markets/btc-updown-5m/snapshots", headers=headers, params=params)
data = response.json()
# Load snapshots into a Pandas DataFrame
df = pd.DataFrame(data["snapshots"])
print(df.head())
