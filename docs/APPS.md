# Apps

The AIWRLD desktop is laid out like a small operating system. Each tool is an
app in its own window. The orb is the agent. When the agent works, you see its
pointer open apps and click through them.

`npm run demo` shows every app with scripted data. Nothing in it is real.

The second half of this page lists the calls the desktop uses for each app.
They are typed in `shared/contract.ts`.

## The apps

App ids are the `AppId` type in `shared/contract.ts`. The agent opens apps by
these ids too.

| App id | App | What it does |
| --- | --- | --- |
| `home` | Home | P&L today and over 7 days, open positions, agent and trader status, wallet SOL, the $AIWRLD price. |
| `activity` | Activity | Everything the agent did, newest first: trades, launches, approvals, vault moves, trader start and stop, alerts. |
| `markets` | Markets | Solana first. New coins as they trade, scored, with flags. A chain picker for the other 14 chains: trending, lanes, coin pages, search, relay-priced paper trades. |
| `positions` | Positions | Equity, open and closed positions, paper money. |
| `wallets` | Wallets | Tracked wallets with confidence and what they buy now. |
| `x` | X | Posts from your watch lists and the coins they mention. |
| `kolscan` | KOLscan | Boards of profitable Solana wallets. |
| `brain` | Brain | The agent's memory as a map. |
| `memory` | Memory | The same memory as a searchable list. |
| `recorder` | Recorder | Every thought, decision and action, with the reason. |
| `chat` | Chat | Conversations with the agent, and approvals. |
| `simlab` | Sim Lab | Record the feed. Race strategies on the same tape. |
| `launch` | Launch | Drafts and launches on Pump.fun. Dry runs until armed. |
| `vault` | Vault | Wallets from your recovery phrase, moves, history. |
| `remote` | Remote | The phone link: pairing, permissions, authenticator, log. |
| `telegram` | Telegram | Your own bot, one owner. |
| `voice` | Voice | Wake word "AI World", or hold to talk. |
| `keys` | Keys | Which keys are set. Values go to the Keychain. |
| `security` | Security | No open ports, owner-only files, secrets in the Keychain. |
| `settings` | Settings | One section per area. |
| `skills` | Skills | Instructions the agent can load. |
| `files` | Files | The agent's workspace folder, read only. |
| `terminal` | Terminal | The agent's sandboxed shell. |

Risky actions wait in Chat. The request shows exactly what will run. **Allow
once** runs it. **Deny** refuses. Requests expire after two minutes. The agent
cannot answer its own request.

## How the desktop talks to the agent

The preload exposes one object, `window.aiwrld`:

```ts
window.aiwrld.call(method, params?)   // Promise<result>; rejects with { code, message }
window.aiwrld.on(topicPrefix, fn)     // subscribe to events; returns unsubscribe()
window.aiwrld.status()                // { connected, daemon, demo, note? }
window.aiwrld.openUrl(url)            // opens an https link in the browser
```

The UI is served from the private `aiwrld://app/` scheme. IPC channels are
`aiwrld:call`, `aiwrld:status`, `aiwrld:open-url` and `aiwrld:evts`.

## Home: `home.summary`

One call fills the Home screen. Refresh it on `trade.*`, `portfolio.update`,
`engine.status` and `vault.status` events, or every 10 to 30 seconds.

```ts
home.summary({}) → {
  at: number,                         // ms
  mode: "paper" | "live",
  chain: "sol" | "bsc",               // the trader's chain; "sol" by default
  unit: "SOL" | "BNB",
  solUsd: number | null,              // price of the unit in USD
  pnl: {
    today: { sol, usd, trades, wins, since },   // realized, positions closed since local midnight
    d7:    { sol, usd, trades, wins, since },   // today and the 6 days before
  },
  positions: { open, valueSol, valueUsd, unrealizedSol },
  agent: {
    state: "idle" | "watching" | "thinking" | "acting" | "trading" | "listening" | "speaking" | "error",
    detail: string,
    trader: "running" | "stopped" | "off",
    strategy: string | null,
    llm: boolean,                     // a model key works
    pendingApprovals: number,
  },
  wallet: { role: "trading" | "vault", address, sol, balanceAt } | null,
}
```

- P&L counts closed positions of the current mode and chain. `sol` is in the
  chain's unit (BNB on BNB Chain). `usd` is null when no price is known.
- `wallet` is the trading wallet when one is set, else the vault wallet. `sol`
  is the last balance read; `balanceAt` says when. Call
  `vault.status { refresh: true }` to read it again.

## Activity: `activity.timeline`

```ts
activity.timeline({
  limit?: number,            // 1..200, default 50
  before?: string,           // the `next` cursor of the page before
  kinds?: ActivityKind[] | "trade,launch",   // filter
  since?: number,            // ms; only rows at or after this time
}) → { items: ActivityItem[], next: string | null }

type ActivityKind = "trade" | "launch" | "approval" | "vault" | "agent" | "alert";
interface ActivityItem {
  id: string;                // stable per event and status, e.g. "trade:<positionId>:close"
  at: number;                // ms
  kind: ActivityKind;
  title: string;             // "Bought $CAT", "Waiting for your yes", "Trader started"
  body: string;              // one short line
  ref: { type: "position" | "paper" | "launch" | "proposal" | "approval" | "transfer"; id: string } | null;
  data: Record<string, unknown>;   // mint, symbol, chain, mode, sizeSol, pnlSol, pnlPct, status …
}
```

- Newest first. Pass `next` back as `before` for older rows. `next` is null on
  the last page.
- New rows also arrive live as the event `activity.new` (an `ActivityItem`).
  Subscribe with `window.aiwrld.on("activity.new", …)`.
- What makes a row: `trade.open`, `trade.close`, relay-priced paper buys and
  sells, `cook.launch` (launched, failed, dry run), `cook.proposal`,
  `agent.approval` (waiting, yes, no, expired), `vault.transfer` (sent,
  confirmed, failed), the trader starting or stopping, and trader errors.
- Rows are kept in the database. The newest 20,000 stay.
- `ref` says what to open: a position in Positions, a launch in Launch, an
  approval in Chat.

## The $AIWRLD widget: `market.officialToken`

```ts
market.officialToken({ refresh?: boolean }) → {
  chain: "sol",
  mint: "EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP",
  symbol: "AIWRLD", name: string, image: string | null,
  priceUsd, mcapUsd, liquidityUsd, change24hPct, volume24hUsd, holders,   // number | null
  source: "relay" | "engine" | "none",
  stale: boolean,            // the relay is failing and this is its last copy
  error: string | null,
  links: { explorer: string, chart: string },
  ts: number,
}
```

- It never throws. When nothing answers, the numbers are null and `source` is
  `"none"`.
- Answers are cached for a few seconds. Poll every 30 to 60 seconds.
  `refresh: true` skips the cache.
- The agent's `markets` tool, action `official`, reads the same thing.

## Other calls by app

| App | Calls | Events |
| --- | --- | --- |
| Markets | `engine.status`, `engine.feed`, `engine.token`, `engine.decisions`, `market.view.get`, `market.view.set`, `market.trending`, `market.lanes`, `market.token`, `market.candles`, `market.holders`, `market.traders`, `market.search`, `market.chains`, `market.paper.*` | `engine.token`, `engine.drop`, `engine.decision`, `engine.status`, `market.view`, `market.paper` |
| Positions | `portfolio.get`, `portfolio.equity`, `portfolio.deposit`, `portfolio.reset`, `trade.positions`, `trade.get`, `trade.buy`, `trade.close` | `trade.*`, `portfolio.update` |
| Trader switch | `engine.start`, `engine.stop`, `engine.strategies` | `engine.status` |
| Settings | `sys.settings.schema`, `sys.config.get`, `sys.config.set` (namespace `engine` for the trader, `chain` for the trading chain) | `config.changed` |
| Launch | `cook.*`, `market.launch.info` | `cook.*` |
| Vault | `vault.*` | `vault.status`, `vault.transfer` |
| Remote | `remote.*`, `totp.*` | `remote.status`, `remote.action`, `remote.otp.needed` |
| Chat | `chat.*`, `agent.approvals`, `agent.approve` | `chat.*`, `agent.approval` |
| Orb and Recorder | `agent.state`, `agent.thoughts` | `agent.state`, `agent.thought`, `agent.action` |

`remote.status` (from the Mac) carries `pairPage`, the phone's sign-in page
(`https://aiwrld.xyz/agents` by default). While a code is open,
`pairing.link` is that page with `#code=XXXX-XXXX`. Show it as a QR code.

`agent.action` events name the app the agent works in by its app id, and point
at a target such as `token:<mint>` or `position:<id>`.
