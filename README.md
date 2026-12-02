# Polymarket Smart Money & Calibrated Consensus — MCP & Python Starter

[![Apify Actor](https://img.shields.io/badge/Apify_Store-RaptorData%2Fpolymarket--whale--tracker-00C853?logo=apify)](https://apify.com/raptordata/polymarket-whale-tracker)
[![MCP Ready](https://img.shields.io/badge/MCP-Hosted_via_mcp.apify.com-7C3AED)](https://mcp.apify.com/?actors=raptordata/polymarket-whale-tracker)
[![Live Terminal](https://img.shields.io/badge/Live_Radar-defiraptor.app-F59E0B)](https://defiraptor.app/en/polymarket)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Connect **Claude Desktop, Cursor, Windsurf, n8n, or Python bots** to longitudinal `$1,000+` Polymarket whale order flow, officially settled wallet track records, `freshWhale` detection, and **equal-weight calibrated consensus** — with **zero runtime scraping** and no CLOB pagination headaches.

> **Free to test:** Runs on [RaptorData/polymarket-whale-tracker](https://apify.com/raptordata/polymarket-whale-tracker) (`$2.00 / 1,000 results`), which works out of the box with Apify's **$5.00/month free tier** (~2,500 items/month free). Or browse live markets free with no sign-up at **[defiraptor.app](https://defiraptor.app/en/polymarket)**.

---

## Why "Raw Whale Win-Rate" Fails (6.6 Million Settled Bets Tested)

Most Polymarket leaderboards rank wallets by raw win-rate or unverified PnL. In practice, many `"95% win-rate"` wallets simply buy **96¢ bonds** hours before resolution.

Since August 2026, [DeFi Raptor](https://defiraptor.app/en/polymarket) has logged every `$1,000+` Polymarket trade every 3 minutes, and it also holds the **full Polymarket history** of each tracked wallet (about 32,000 wallets, back to their first trade), joined against official market resolutions. A wallet is flagged `smartMoney` **only** when, across its full history of `$1,000+` orders (the flag is recomputed every 6 hours and describes the wallet today, not at the time of each trade):
1. It has **10+ officially resolved markets**,
2. Its win rate beats the average price it paid by **at least +5 percentage points** (`edgePoints >= 5`), and
3. Its average entry price is **85¢ or lower** (filtering out late bond clippers).

### Out-of-Sample Backtest Summary (Zero Look-Ahead, 10 Non-Overlapping Periods, Jul 2025 – Nov 2026)

| Signal (evaluated strictly on bets opened *after* each cutoff) | Sample | Win rate minus price paid |
| :--- | :--- | :--- |
| Single wallet flagged `smartMoney` before cutoff | 64,262 bets | **+1.0 pts** *(±0.4 CI95; weak alone)* |
| Unflagged wallets with 10+ resolved markets | 899,252 bets | −0.1 pts *(±0.2)* |
| **3+ `smartMoney` wallets on one side, leading by 2+ (`1 wallet = 1 vote`)** | 3,067 markets | **+4.0 pts** *(±1.5 CI95)* |
| **5+ `smartMoney` wallets on one side, leading by 3+** | 1,121 markets | **+7.6 pts** *(±2.6 CI95)* |
| Same `3+ / 2+` consensus rule using unflagged 10+ wallets | 58,604 markets | +0.7 pts *(±0.3)* |

**Honest takeaways:**
- Following a **single** calibrated whale is barely distinguishable from market odds out of sample.
- Signal emerged when **3 or more distinct calibrated wallets clustered on the same outcome with a 2+ wallet margin** (`1 wallet = 1 vote`, regardless of dollar size).
- Because we only count orders `>= $1,000`, wallet counts are a floor. No fees or slippage; every wallet in the test was active in late 2026 (wallets that lost and quit are missing, for flagged and control alike). Treat consensus as a quantitative filter, not financial advice.

---

## 1. Connect to Claude Desktop / Cursor / Windsurf via MCP (Zero Code)

Apify's official hosted MCP server exposes `raptordata/polymarket-whale-tracker` directly as an agent tool. All you need is a free [Apify API Token](https://console.apify.com/settings/integrations).

### Claude Desktop (`claude_desktop_config.json`) or Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "polymarket-smart-money": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?actors=raptordata/polymarket-whale-tracker",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    }
  }
}
```

*(If your MCP client supports native Streamable HTTP / SSE headers, point it directly to `https://mcp.apify.com/?actors=raptordata/polymarket-whale-tracker` with `Authorization: Bearer <APIFY_TOKEN>`.)*

### Example Prompts for Your AI Agent
- *"Check `hotMarkets` over the last 7 days and list markets where `smartWallets >= 3` and one outcome leads by at least 2 calibrated wallets."*
- *"Pull `whaleTrades` above $25,000 in the last 12 hours where `smartMoneyOnly` is true or `freshWhale` is true."*
- *"Run `topWhales` sorted by `edge` in `politics` and summarize the top 5 active calibrated wallets."*

---

## 2. Python Quickstart (15 Lines)

```bash
pip install apify-client pandas
```

```python
import os
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_API_TOKEN"])

# Fetch active markets with the most $1k+ whale activity & calibrated-wallet breakdown
run = client.actor("raptordata/polymarket-whale-tracker").call(
    run_input={"mode": "hotMarkets", "days": 7, "maxItems": 100}
)

items = client.dataset(run["defaultDatasetId"]).list_items().items

# Filter for validated consensus clusters: 3+ calibrated wallets & 2+ wallet lead
clusters = []
for m in items:
    sides = sorted(m.get("smartMoneySides") or [], key=lambda s: s["wallets"], reverse=True)
    total_smart = sum(s["wallets"] for s in sides)
    lead = sides[0]["wallets"] - (sides[1]["wallets"] if len(sides) > 1 else 0) if sides else 0
    if total_smart >= 3 and lead >= 2:
        clusters.append({
            "market": m.get("market"),
            "leading_side": sides[0]["outcome"],
            "split": " vs ".join(f"{s['outcome']}:{s['wallets']}" for s in sides),
            "sonar_url": m.get("marketUrl"),
        })

print(pd.DataFrame(clusters).to_string(index=False))
```

See [`notebooks/polymarket_smart_money_consensus.ipynb`](notebooks/polymarket_smart_money_consensus.ipynb) for a complete runnable notebook, and [`workflows/n8n-polymarket-consensus-telegram-alert.json`](workflows/n8n-polymarket-consensus-telegram-alert.json) for an automated Telegram alert workflow (every 6 hours and 20 markets per run by default, which stays inside Apify's free monthly credit).

---

## 5 Query Modes Available

| `mode` | One dataset item represents | Key fields |
| :--- | :--- | :--- |
| `whaleTrades` | Single `$1,000+` trade | `notionalUsd`, `price`, `side`, `smartMoney`, `freshWhale`, `walletWinRate`, `category` |
| `topWhales` | Ranked wallet with `10+` settled markets | `edgePoints`, `winRate`, `avgEntryPrice`, `smartMoney`, `specialty` |
| `walletProfiles` | Full dossier for given `0x…` addresses | Settled history, open positions, estimated PnL |
| `marketPositions` | Both sides of given `conditionIds` | `smartYesCount`, `smartNoCount`, `smartMoneySides`, positioned wallets |
| `hotMarkets` | Highest whale-flow markets (`1–30d`) | `smartWallets`, `smartMoneySides`, `whaleVolumeUsd`, `marketUrl` |

---

## Links
- **Free Live Web Terminal (No Sign-Up):** [https://defiraptor.app/en/polymarket](https://defiraptor.app/en/polymarket)
- **Apify Store Actor:** [https://apify.com/raptordata/polymarket-whale-tracker](https://apify.com/raptordata/polymarket-whale-tracker)
- **Live $25k+ Alerts on Telegram:** [https://t.me/DefiRaptorApp](https://t.me/DefiRaptorApp)
- **X / Updates:** [https://x.com/DeFiRaptorApp](https://x.com/DeFiRaptorApp)

## License
MIT
