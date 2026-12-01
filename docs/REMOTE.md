# AIWRLD Remote: how a phone reaches the agent

AIWRLD runs on a Mac and opens no listening port. To be reachable from a
phone it dials **out** to a relay: the AIWRLD web app at
[aiwrld.xyz](https://aiwrld.xyz). The phone app, at
[aiwrld.xyz/agents](https://aiwrld.xyz/agents), connects to the same relay.
The relay introduces the two and passes sealed frames between them. It cannot
read them or forge them.

The relay address is a setting on the Mac (`remote.relayUrl`, entered in the
Remote app). The default is `https://aiwrld.xyz`. You can point it at a relay
you run yourself. Nothing in the protocol below depends on the host name.

How the address is used:

- The daemon turns `https://host[/path]` into `wss://host[/path]` and opens
  `wss://host[/path]/api/agent`. A trailing `/api/agent` the owner typed is
  dropped first. `remote.relayUrl` may not hold a user name, password, `?` or `#`.
- The pairing page is `https://host[/path]/agents`. `remote.status` (Mac only)
  returns it as `pairPage`. While a pairing code is open it also returns
  `pairing.link = "<pairPage>#code=<XXXX-XXXX>"`. The desktop shows that link as
  a QR code. The code sits in the fragment, so it never reaches the server in a
  request line. The page reads `location.hash`, fills the code box, and then
  clears the hash with `history.replaceState`.
- The market data calls (`/api/market/*`, section 8) go to the same host as
  `https://host`, unless the owner set another market relay.

```
 phone app (PWA) ── wss ──▶  relay (aiwrld.xyz)  ◀── wss ── daemon on the Mac
        └────────── end-to-end encrypted JSON-RPC ──────────┘
```

Three independent locks protect an agent:

1. **Account.** The relay only routes a signed-in account (Clerk) to agents that
   account owns. One account owns at most 5 agents. One agent has one owner.
2. **Device key.** Each phone or browser has its own key, made on the device and
   never exported. The agent only talks to device keys the owner approved on
   the Mac. A valid account on an unpaired device gets nothing.
3. **Authenticator.** Vault and bundle actions (and real-money actions, by
   default) need a 6-digit code from an authenticator app. The authenticator
   can only be added on the Mac.

What a phone may do is decided on the Mac (`remote.perms`) and can never be
changed from a phone.

## 1. Shared crypto

`core/src/remote/e2e.js` is the source of truth. It uses WebCrypto only and has
no imports, so the same file runs in Node 24 and in a browser. The relay's web app
keeps a byte-identical copy (`lib/e2e/src/e2e.js`); its test compares the
SHA-256 of the two when both repos are present.

All binary values are base64url without padding. Ids are `keyId(pub)`: the
first 16 bytes of SHA-256 of the raw public key (22 characters).

Domain labels. Every hash and signature starts with a fixed ASCII label. The
relay and the phone must use the same bytes:

| Label | Used in |
| --- | --- |
| `aiwrld-agent-v1:` | `signChallenge` / `verifyChallenge`: ECDSA P-256 SHA-256 over `label ‖ nonce bytes` |
| `aiwrld-pair-code-v1:` | `pairCodeHash(code)` = SHA-256 of `label ‖ normalized code` (upper case, only A-Z and 0-9, 8 characters) |
| `aiwrld-pair-commit-v1:` | `pairCommit(devicePub, deviceNonce)` = SHA-256 of `label ‖ devicePub ‖ deviceNonce` |
| `aiwrld-pair-sas-v1:` | `pairSas(...)` = SHA-256 of `label ‖ agentSignPub ‖ agentDhPub ‖ devicePub ‖ agentNonce ‖ deviceNonce`, its first 4 bytes as a big-endian unsigned number, mod 1,000,000, shown as `"482 913"` |
| `aiwrld-e2e-v1:<sid>` | HKDF-SHA-256 `info` for the session keys; salt = `deviceNonce ‖ agentNonce` |

The authenticator issuer name is `AIWRLD`.

| Name | What |
| --- | --- |
| agent identity | ECDSA P-256 key (`signPub`, signs the relay challenge) and ECDH P-256 key (`dhPub`). Stored as one JSON value in the macOS Keychain: service `aiwrld.remote_identity`, account `aiwrld`. `agentId = keyId(signPub)`. |
| device key | ECDH P-256 pair, non-extractable, kept in the browser's IndexedDB. `deviceId = keyId(devicePub)`. |

## 2. Relay endpoints

Everything is under `/api`. JSON bodies. Errors are `{ error: { code, message } }`.

### 2.1 Agent socket: `GET /api/agent` (WebSocket, JSON text frames)

| Dir | Frame | Meaning |
| --- | --- | --- |
| R→A | `{t:"challenge", nonce}` | sent on connect |
| A→R | `{t:"auth", agentId, signPub, sig, name, version}` | `sig = signChallenge(signKey, nonce)`. The relay checks the signature and that `agentId = keyId(signPub)`. |
| R→A | `{t:"ready", paired, owner?, devices}` | `owner` is `{id, label}`; `devices` is the relay's list of device ids for this agent. Or `{t:"error", code, message}` and close. |
| A→R | `{t:"pair.open", codeHash, expiresAt}` | open a pairing window (`codeHash = pairCodeHash(code)`); at most one per agent; the relay keeps it in memory only, 5 minutes at most |
| R→A | `{t:"pair.opened", expiresAt}` | |
| A→R | `{t:"pair.close"}` | |
| R→A | `{t:"pair.request", rid, account:{id,label}, deviceName, commit}` | a signed-in client typed the code |
| A→R | `{t:"pair.key", rid, signPub, dhPub, nonce}` | forwarded to that client |
| R→A | `{t:"pair.reveal", rid, devicePub, nonce}` | the agent checks `pairCommit(devicePub, nonce) === commit`, then shows the six digits (`pairSas`) on the Mac and waits for the owner |
| A→R | `{t:"pair.result", rid, ok, deviceId?, reason?}` | on `ok` the relay stores the agent row (owner = that account) and the device row, then tells the client |
| R→A | `{t:"pair.stored", rid, ok, code?}` | `ok:false` with `E_LIMIT` (the account already has 5 agents) or `E_OWNED` (the agent belongs to another account) |
| R→A | `{t:"c", sid, deviceId, d}` | a frame from a client session (section 3) |
| A→R | `{t:"a", sid, d}` | a frame for that client session |
| R→A | `{t:"c.gone", sid}` | the client socket closed |
| A→R | `{t:"push", title, body, tag?, url?, deviceIds?}` | Web Push to the owner's subscriptions (all, or the listed devices). Short text only, at most 300 characters in all. |
| A→R | `{t:"device.remove", deviceId}` / `{t:"unpair"}` | forget one device / the whole pairing |
| R→A | `{t:"device.removed", deviceId}` / `{t:"unpaired"}` | the owner did it from the phone |
| both | `{t:"ping"}` → `{t:"pong"}` | the agent pings every 25 s and reconnects after 60 s of silence |

The relay accepts one live socket per agent; a newer authenticated socket
replaces the older one. Reconnect uses backoff from 1 s to 60 s with jitter.

### 2.2 Client REST (Clerk session; `Authorization: Bearer <session token>`)

| Call | Result |
| --- | --- |
| `GET /api/healthz` | `{ status: "ok" }` (no auth) |
| `GET /api/config` | `{ clerkPublishableKey?, clerkProxyUrl?, devLogin: boolean, vapidPublicKey?, version }` (no auth). `clerkProxyUrl` is set when the host serves Clerk through its own address; the app hands it to Clerk as is. |
| `GET /api/me` | `{ user: { id, label, imageUrl? }, limits: { agents: 5 } }` |
| `GET /api/agents` | `[{ id, name, online, lastSeenAt, createdAt, devices, paired }]`; `paired` says whether the device named in the `X-Device-Id` header is linked to that agent |
| `PATCH /api/agents/:id` `{ name }` | rename (a label on the relay only) |
| `DELETE /api/agents/:id` | unpair; the agent is told (`unpaired`) now or at its next connect |
| `DELETE /api/agents/:id/devices/:deviceId` | remove one device |
| `POST /api/push/subscribe` `{ deviceId, subscription }` | store a Web Push subscription |
| `POST /api/push/unsubscribe` `{ endpoint }` | |

Every call filters by the signed-in account id. An agent or device that belongs
to someone else is `404`, never `403`.

### 2.3 Client socket: `GET /api/client` (WebSocket)

| Dir | Frame | Meaning |
| --- | --- | --- |
| C→R | `{t:"auth", token, deviceId}` | first frame, within 10 s; again at least every 10 minutes with a fresh token (the relay closes sockets whose last auth is older than 15 minutes) |
| R→C | `{t:"ready", user, agents}` | same shape as `GET /api/agents` |
| R→C | `{t:"presence", agentId, online, lastSeenAt}` | |
| C→R | `{t:"pair.claim", code, deviceName, commit}` | `commit = pairCommit(devicePub, deviceNonce)`; the relay hashes the code and looks for an open pairing window |
| R→C | `{t:"pair.key", rid, agentId, signPub, dhPub, nonce}` | |
| C→R | `{t:"pair.reveal", rid, devicePub, nonce}` | the client now shows the six digits |
| R→C | `{t:"pair.result", rid, ok, agent?, code?}` | `code` is `"E_DENIED"` when the owner pressed "Do not allow" on the Mac; other codes mean the pairing code was wrong, used or timed out |
| R→C | `{t:"pair.error", code}` | `E_CODE` (wrong or expired), `E_RATE`, `E_LIMIT`, `E_OWNED`, `E_OFFLINE` |
| C→R | `{t:"c", agentId, sid, d}` | forwarded only when the account owns the agent and this device is linked to it |
| R→C | `{t:"a", agentId, sid, d}` | |
| R→C | `{t:"a.gone", agentId}` | the agent went offline; its sessions are dead |

Pairing codes: 5 wrong claims per account or per IP address in 10 minutes lock
that account or address out for 10 minutes. A code works once.

### 2.4 What the relay stores

Postgres, four tables: `agents (id, owner_id, name, sign_pub, created_at, last_seen_at)`,
`devices (id, agent_id, owner_id, name, created_at, last_seen_at)`,
`push_subscriptions (id, owner_id, device_id, endpoint, p256dh, auth, created_at)`,
`pair_attempts` (rate limiting; may be in memory). No chat, no trades, no
balances, no keys. Frames are never logged.

## 3. Sessions (inside `d`)

`sid` is a random 16-byte id chosen by the client. `d` is one of:

| From | `d` | |
| --- | --- | --- |
| device | `{k:"open", eph, nonce}` | a fresh ephemeral key and nonce |
| agent | `{k:"accept", eph, nonce, n, c}` | the agent's ephemeral key and nonce plus the first sealed frame: `{hello:{version, name, mode, perms, otp:{enrolled, unlockedUntil}}}` |
| agent | `{k:"reject", reason}` | `unknown_device`, `disabled`, `busy` (more than 4 sessions), `bad` |
| both | `{k:"m", n, c}` | a sealed frame |
| both | `{k:"close"}` | |

Keys: `createSession({role, staticKey, theirStaticPub, ephemeralKey, theirEphemeralPub, agentNonce, deviceNonce, sid})`.
The agent looks the device's static key up by `deviceId` in its own list (not
the relay's). A frame that fails to open ends the session.

Sealed payloads are the same JSON-RPC the local socket speaks:

```
→ {id, method, params}          ← {id, result} | {id, error:{code, message}}
→ {id, method:"sub", params:{topics:[…]}}       ← {event, data, ts}
```

The agent runs each call as `rpc.call(method, params, { client: "remote", device: {id, name}, otp: <unlocked> })`
after the checks in section 4. Limits: 1 MB per frame, 30 calls per second per
session, 4 sessions per agent.

**Hello again.** When the owner changes a phone switch, the paper or live mode, or the authenticator on the Mac, the agent sends `{hello:{…}}` again (sealed, no `id`) to every open session whose copy is out of date. The phone replaces its copy and redraws. It is information for the screen only: the agent checks every call against its own state, never against what a phone believes.

## 4. What a phone may call

Anything not listed is refused with `E_FORBIDDEN`. `perm` names a switch in
`remote.perms`; when it is off the call fails with `E_PERM`. `otp` means an
authenticator code must be in force (`remote.otp` within the last
`otp.windowSec` seconds, default 120, for this device): `E_OTP_SETUP` when no
authenticator is enrolled (the Mac then shows the enrolment screen),
`E_OTP_REQUIRED` otherwise.

| Calls | perm | otp |
| --- | --- | --- |
| `sys.status`, `sys.ping`, `remote.status`, `remote.log`, `totp.status`, `remote.otp` | | |
| `home.summary`, `activity.timeline`, `market.officialToken` | | |
| `engine.status`, `engine.feed`, `engine.token`, `engine.decisions`, `engine.strategies`, `engine.adapt.status`, `engine.gmgn.status`, `agent.spend`, `memory.digest`, `trade.positions`, `trade.get`, `portfolio.get`, `portfolio.equity`, `wallets.list`, `wallets.signals`, `kol.leaderboard`, `x.feed`, `x.status`, `x.watches`, `memory.search`, `memory.get`, `memory.stats`, `agent.state`, `agent.thoughts`, `agent.approvals`, `llm.status` | | |
| `chat.send`, `chat.stop`, `chat.sessions`, `chat.history` | chat | |
| `engine.start`, `engine.stop`, `trade.buy`, `trade.close`, `portfolio.deposit` (paper) | trade; with the Mac in live mode also liveTrade | live mode and `otp.forLive` |
| `agent.approve` | approve | yes |
| `cook.status`, `cook.settings.get`, `cook.drafts`, `cook.draft.get`, `cook.launches`, `cook.get`, `cook.proposals`, `cook.check`, `cook.cost` | | |
| `cook.draft`, `cook.draft.update`, `cook.draft.image`, `cook.draft.discard`, `cook.settings.set`, `cook.decide`, `cook.refresh` | cook | when the patch or draft touches `bundle` |
| `cook.launch`, `cook.claim`, `cook.sweep` | cook | when cooking is armed and `otp.forLive`, or when the launch uses bundle wallets |
| `cook.panic`, and `cook.settings.set {enabled:false}` | none: stopping is always allowed | |
| `vault.status`, `vault.transfers` | | |
| `vault.wallet.create`, `vault.wallet.set`, `vault.transfer`, `vault.distribute`, `vault.sweep` | vault | always |

Never from a phone, whatever the switches say: `sys.keys.*`, `sys.config.*`,
`trade.arm`, `cook.arm`, `vault.arm`, `vault.authority`, `vault.gmgn.set`,
`vault.withdraw`, `vault.seed.*`, `totp.enroll.*`, `totp.disable`,
`telegram.*`, `voice.*`, `skills.*`, `files.*`, `memory.add`, `memory.delete`,
`sim.*`, `x.watch.*`, `wallets.track`, `wallets.untrack`, `portfolio.reset`,
every `remote.*` call except the three in the first row.

Results are trimmed for a phone: `sys.status` loses `host`, `pid` and
`clients`; `remote.status` loses `pairing`, `pairPage`, `relayUrl` and `lastError`.

Events a phone may subscribe to: `agent.*`, `activity.new`, `engine.*`,
`trade.*`, `portfolio.*`, `wallet.signal`, `x.post`, `chat.*`, `cook.*`,
`vault.*`, `remote.action`. Never `log.line`, `sys.keys`, `config.changed`,
`remote.status`, `remote.otp.needed`, `voice.*`, `telegram.*`.

Every call that is not a plain read is written to the action log
(`remote.log`), allowed or refused, with the device, the method, a one-line
summary without amounts hidden, and whether a code was in force.

## 5. Authenticator (TOTP)

RFC 6238: SHA-1, 6 digits, 30 seconds, a 20-byte secret, one step of clock
drift either way. The secret is in the Keychain (service `aiwrld.totp`). Enrolment is
`totp.enroll.start` → scan the QR on the Mac's screen → `totp.enroll.confirm`
with a code, all Mac only. A code is accepted once. Five wrong codes in a row
lock code entry for 5 minutes. `remote.otp {code}` unlocks the calling device
for `otp.windowSec` seconds (0 = every gated call needs its own fresh code).

The agent never needs a code: it is not a phone. What the agent may do with
money is set by `cook.agentLaunch`, the budgets, and `vault.authority`.

## 6. Notifications

The agent sends `{t:"push"}` for: a trade opened or closed, an approval
waiting, a launch proposal waiting, a launch done or failed, a vault transfer,
the trader stopping on an error, and a phone action that was refused. With
`notify.level = "private"` the text is only "AIWRLD has an update". The text
of a push passes through the relay and the browser vendor's push service, so it
is not end-to-end encrypted; keep it short and free of addresses.

The relay hands the phone's service worker a JSON payload
`{ title, body, tag?, url? }`. `tag` groups repeats of the same thing, and two
tags carry buttons: `approval:<id>` (a trade waiting for a yes) and
`proposal:<id>` (a launch the agent proposes) show Approve and Skip on the
notification itself. Pressing one opens the app, which sends the answer over
the sealed session like any other call; the relay never sees it. `url` is the
in-app address to open, for example `#/more/launches`.

## 7. Local development

- Relay without Clerk keys and `NODE_ENV !== "production"`: `Authorization: Bearer dev:<name>`
  signs in as account `dev_<name>`. Never active in production.
- Daemon: `remote.relayUrl` must be `wss://…`. `ws://127.0.0.1` and
  `ws://localhost` are accepted only with `AIWRLD_REMOTE_INSECURE=1` (tests).
- `core/test/helpers/mock-relay.js` implements sections 2.1 and 2.3 in memory
  for the daemon's tests.
  Its fake phone (`createFakePhone({ url, account, deviceName, origin })`) can
  also talk to the real relay: pass `origin`, because the relay refuses a
  client socket whose `Origin` is not its own site (local origins are allowed
  only outside production and deployments).
- The relay closes a socket that sends a frame over 1 MB, and holds at most
  5 agents per account.

## 8. Market data routes (same host)

The Mac also reads public market data from the relay host. These are plain
`GET` calls with no sign-in and nothing about the owner. Every answer is JSON;
errors are `{ error: { code, message } }` with `E_NOT_FOUND` (404), `E_RATE`
(429, with `Retry-After`), `E_UPSTREAM` (5xx) or `E_NOT_SET_UP` (503).
`core/src/market/client.js` lists the exact fields it reads, and
`core/test/helpers/fake-market-relay.js` is a working stand-in.

| Route | Answer |
| --- | --- |
| `/api/market/trending?chain=&window=&limit=` | `{ chain, window, coins: Coin[], ts }` |
| `/api/market/lanes?chain=[&lp_<lane>=&qt_<lane>=]` | `{ chain, fresh: Coin[], soon: Coin[], graduated: Coin[], ts }` |
| `/api/market/token/<address>?chain=` | one coin page (`Coin` plus `stats`, `safety`, `pool`, `dev`) |
| `/api/market/token/<address>/candles?chain=&res=&to=&limit=` | `{ res, candles: [{ t, o, h, l, c, v }] }` |
| `/api/market/token/<address>/holders?chain=` | `{ holders: [...] }` |
| `/api/market/token/<address>/traders?chain=` | `{ traders: [...] }` |
| `/api/market/search?q=&chain=` | `{ coins: Coin[] }` |
| `/api/market/official` | `{ show, name, symbol, mint, chain, status, note, image, coin, ts }` |
| `/api/market/overview` | `{ solUsd, live, ts }` |

Chain ids: `sol` (the default), `bsc`, `elysium`, `hyperevm`, `base`, `eth`,
`robinhood`, `arbitrum`, `avalanche`, `arc`, `monad`, `xlayer`, `stable`,
`megaeth`, `tron`.

The official token is **$AIWRLD** on Solana, mint
`EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP`. `/api/market/official` should
answer `{ show: true, symbol: "AIWRLD", name: "AIWRLD", mint: "EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP", chain: "sol", … }`.
The desktop's $AIWRLD widget calls `market.officialToken`, which reads
`/api/market/token/EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP?chain=sol`.
