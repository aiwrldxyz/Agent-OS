<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/lockup-night.png">
    <img src="brand/lockup-day.png" alt="AIWRLD" width="320">
  </picture>
</p>

<p align="center">
  <b>AIWRLD Agent OS</b><br>
  An AI trading agent that runs on your Mac.
</p>

<p align="center">
  <a href="https://aiwrld.xyz">aiwrld.xyz</a> ·
  <a href="docs/GETTING-STARTED.md">Getting started</a> ·
  <a href="docs/APPS.md">Apps</a> ·
  <a href="docs/TRADING.md">Trading</a> ·
  <a href="docs/SECURITY.md">Security</a> ·
  <a href="docs/REMOTE.md">Phone link</a>
</p>

> **Paper money first.** AIWRLD trades paper money until you arm live trading
> at the Mac with a typed phrase. Live trading exists on Solana only, and it has
> not been proven with real money. Nothing here is financial advice.

## What it is

AIWRLD has two parts. Both run on your Mac.

- **The agent.** A background process. It watches new coins, scores them, runs
  the trader, keeps a memory, and talks to you by chat, voice, Telegram and
  your phone.
- **The desktop.** A window onto the agent, laid out like a small operating
  system. Each tool is an app. The orb is the agent itself.

Solana is the default chain. The agent reads every pump.fun trade itself. It
can also watch BNB Chain (Four.meme and Flap). Thirteen more chains show market
data through the relay at aiwrld.xyz.

The agent opens no network ports. It only dials out. Keys live in the macOS
Keychain and nowhere else.

## What you get

| | |
| --- | --- |
| **Home** | P&L today and over 7 days, open positions, agent status, wallet balance and the $AIWRLD price. |
| **Activity** | One feed of what the agent did: trades, launches, approvals, vault moves, alerts. |
| **Markets** | New coins on Solana as they trade, scored, with the reasons. Trending lists, lanes and coin pages for the other chains. |
| **Trader** | Fourteen rule-based strategies, a hard stop, fee checks, and no entries while the feed runs late. |
| **Sim Lab** | Record the live feed, then race every strategy on the same tape. |
| **Memory and Brain** | Every closed trade is filed with its reasons. Brain draws what the agent learned as a map. |
| **Chat, voice, Telegram** | Talk to the agent. Say "AI World" to wake it. Risky actions wait for your yes. |
| **Launch and Vault** | Launch coins on Pump.fun from wallets made from one recovery phrase. Dry runs until you arm it. |
| **Phone** | Pair a phone at aiwrld.xyz/agents. Messages are sealed end to end. |

## $AIWRLD

The official token is **$AIWRLD** on Solana:

```
EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP
```

The Home screen shows its price, market cap and holders.

## Download the app

Get the zip for your Mac from the
[releases page](https://github.com/aiwrldxyz/Agent-OS/releases):

| Your Mac | File |
| --- | --- |
| Apple silicon | `AIWRLD-mac-arm64.zip` |
| Intel | `AIWRLD-mac-x64.zip` |

1. Unzip it. Drag **AIWRLD.app** into **Applications**.
2. The first time, right-click AIWRLD.app and choose **Open**. The app is not
   notarized by Apple yet. Or run
   `xattr -dr com.apple.quarantine /Applications/AIWRLD.app`.

You can also download it from the Agents page at [aiwrld.xyz/agents](https://aiwrld.xyz/agents).
Docs are on the site too: [aiwrld.xyz/docs](https://aiwrld.xyz/docs).

The app keeps its data in `~/Library/Application Support/AIWRLD`.

## Keys

Add keys in the Keys app. They go into the Keychain (service `aiwrld.<name>`).
No call ever returns a key.

| Key | What it turns on | Needed? |
| --- | --- | --- |
| `anthropic` or `openrouter` | The chat agent. | One of the two, for chat |
| `rpc_url` | Your own Solana RPC. The public one runs late. | Strongly advised |
| `gmgn`, `gmgn_private` | Token risk and wallet data; real swaps on Solana. | Optional; `gmgn_private` only for live trading |
| `x_bearer`, `xai` | The X watcher. | Optional |
| `telegram` | Your own Telegram bot. | Optional |
| `elevenlabs` | A better speaking voice. | Optional |
| `pumpportal`, `pinata` | Launches from your vault wallets. | Only for launches |
| `bsc_rpc_url`, `elysium_rpc_url` | Your own nodes for those chains. | Optional |

Without keys, the market view, the paper trader, the sims and the memory still work.

## Chains

| Chain | What AIWRLD does |
| --- | --- |
| Solana (default) | Reads pump.fun itself. Paper and live trading. Launches on Pump.fun. |
| BNB Chain | Reads Four.meme and Flap itself. Paper trading only. |
| Elysium, HyperEVM, Base, Ethereum, Robinhood Chain, Arbitrum, Avalanche, Arc, Stable | Market data through the relay. Paper trades in paper dollars. |
| Monad, X Layer, MegaETH, Tron | Coin pages and search only. |

Launches on chains other than Solana are coming soon.

## Docs

- [Getting started](docs/GETTING-STARTED.md)
- [Apps](docs/APPS.md)
- [Trading](docs/TRADING.md)
- [Security](docs/SECURITY.md)
- [Phone link and relay protocol](docs/REMOTE.md)
- [Agent](docs/AGENT.md), [Voice](docs/VOICE.md), [Voice notes on Telegram](docs/VOICE-CALLS.md)
