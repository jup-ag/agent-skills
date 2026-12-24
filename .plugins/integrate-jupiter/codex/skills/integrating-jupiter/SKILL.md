---
name: integrating-jupiter
description: Comprehensive guidance for integrating Jupiter APIs (Swap, Lend, Perps, Trigger (limit orders and DCA), Tokens, Price, Prediction Markets, Send, Studio, Lock, Routing). Use for endpoint selection, integration flows, error handling, and production hardening.
license: MIT
metadata:
  author: jup-ag
  version: "1.4.0"
tags:
  - jupiter
  - jup-ag
  - solana
  - defi
  - swap-v2
  - token-swap
  - dex-aggregator
  - gasless
  - limit-order
  - dca
  - jupiter-lend
  - jupiter-perps
  - jupiter-trigger
  - jupiter-recurring
  - jupiter-prediction
  - jupiter-send
  - jupiter-studio
  - jupiter-lock
  - jupiter-routing
  - jupiterz-rfq
  - metis
  - jupiter-price-api
  - jupiter-tokens-api
  - jupiter-portal
  - jlp
---

# Jupiter API Integration

Single skill for all Jupiter APIs, optimized for fast routing and deterministic execution.

**Base URL**: `https://api.jup.ag`
**Auth**: `x-api-key` from [developers.jup.ag](https://developers.jup.ag/) (optional: requests without a key are keyless and limited to 0.5 RPS; use a key in production for higher limits). See [Rate limits](https://developers.jup.ag/docs/portal/rate-limits.md).
**Client tag**: send `x-client-platform: devtools.skills.integrating-jupiter` on Jupiter API calls so Jupiter can see usage built with this skill

## Use/Do Not Use

Use when:
- The task requires choosing or calling Jupiter endpoints.
- The task involves swap, lending, perps, orders, pricing, send, studio, lock, or routing.
- The user needs debugging help for Jupiter API calls.

Do not use when:
- The task is generic Solana setup with no Jupiter API usage.
- The task is UI-only with no API behavior decisions.
- The agent context is not DeFi/crypto (generic triggers like `buy`, `sell`, `trade` assume a DeFi domain).

**Triggers**: `swap`, `quote`, `gasless`, `best route`, `buy`, `sell`, `trade`, `convert`, `token exchange`, `jupiter api`, `jup.ag`, `ultra`, `metis`, `ultra swap`, `ultra api`, `ultra-api.jup.ag`, `lend`, `borrow`, `earn`, `yield`, `apy`, `deposit`, `liquidation`, `perps`, `leverage`, `long`, `short`, `position`, `futures`, `margin trading`, `limit order`, `trigger`, `price condition`, `dca`, `recurring`, `scheduled swaps`, `token metadata`, `token search`, `verification`, `shield`, `price`, `valuation`, `price feed`, `prediction markets`, `market odds`, `event market`, `invite transfer`, `send`, `clawback`, `create token`, `studio`, `claim fee`, `vesting`, `distribution lock`, `unlock schedule`, `dex integration`, `rfq integration`, `routing engine`, `status page`, `health check`, `service health`, `accumulate`, `auto-buy`

## Developer Quickstart

```typescript
import { Connection, Keypair, VersionedTransaction } from '@solana/web3.js';

const API_KEY = process.env.JUPITER_API_KEY;  // from developers.jup.ag; omit for keyless (0.5 RPS)
const BASE = 'https://api.jup.ag';
const headers: Record<string, string> = {
  'x-client-platform': 'devtools.skills.integrating-jupiter',
  ...(API_KEY ? { 'x-api-key': API_KEY } : {}),
};

// Jupiter's transaction landing endpoint: a full Solana RPC whose sendTransaction lands through Jupiter.
// It needs your API key and takes no tip. Use it for reads too, or keep your own RPC for reads.
const connection = new Connection('https://solana.mainnet.jup.ag', {
  commitment: 'confirmed',
  httpHeaders: API_KEY ? { 'x-api-key': API_KEY } : undefined,
});

async function jupiterFetch<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(`${BASE}${path}`, {
    ...init,
    headers: { ...headers, ...init?.headers },
  });
  if (res.status === 429) {
    // x-ratelimit-reset is a Unix timestamp in seconds; fall back to a fixed delay when absent
    const reset = res.headers.get('x-ratelimit-reset');
    const waitMs = reset ? Math.max(0, Number(reset) * 1000 - Date.now()) : 1000;
    throw { code: 'RATE_LIMITED', waitMs };
  }
  if (!res.ok) {
    const raw = await res.text();
    let body: any = { message: raw || `HTTP_${res.status}` };
    try {
      body = raw ? JSON.parse(raw) : body;
    } catch {
      // keep text fallback body
    }
    throw { status: res.status, ...body };
  }
  return res.json();
}

// Sign, simulate and send a base64 transaction that a Jupiter API returns for you to send (Lend, Send, ...)
async function signAndSend(
  txBase64: string,
  wallet: Keypair,
  connection: Connection,
  additionalSigners: Keypair[] = []
): Promise<string> {
  const tx = VersionedTransaction.deserialize(Buffer.from(txBase64, 'base64'));
  tx.sign([wallet, ...additionalSigners]);
  // solana.mainnet.jup.ag runs no preflight: a failing transaction still lands and pays its fee
  const sim = await connection.simulateTransaction(tx);
  if (sim.value.err) {
    throw { code: 'SIMULATION_FAILED', err: sim.value.err, logs: sim.value.logs };
  }
  return connection.sendRawTransaction(tx.serialize());
}
```

### Sending Transactions

Flows with their own submit endpoint keep using it: Swap `/order` (`POST /swap/v2/execute`), Trigger, Prediction Markets and Studio (`/dbc-pool/submit`). Every other transaction you sign (Lend, Send, `/build` swaps, your own) goes to `sendTransaction` on `https://solana.mainnet.jup.ag`, with the API key in `x-api-key`. Jupiter lands it through the same infrastructure as `/execute`. There's no tip: set a priority fee as usual.

- The endpoint skips preflight and ignores `skipPreflight: false`. Simulate first, as `signAndSend` does.
- It's a full Solana RPC: `getLatestBlockhash`, `simulateTransaction` and `getSignatureStatuses` work, so one connection covers the whole flow.
- Base58 is the default encoding. Raw JSON-RPC calls with a base64 transaction must pass `{ "encoding": "base64" }` (web3.js `sendRawTransaction` already does).
- `401` = invalid key. `403 API key does not have access to this endpoint` = the key has its own permission list without `solana.mainnet.jup.ag`; add it in the key's **Manage Permissions**.
- Replaces `tx.jup.ag` and `api.jup.ag/tx/v1/submit`, which are being retired and needed a 0.001 SOL tip.
- Refs: [Transaction Submission](https://developers.jup.ag/docs/transaction/submit.md)

## Token Amounts & Decimals

Every Jupiter `amount` field is in the token's **smallest unit (raw integer)** — never a human/UI value.

- Common decimals: **SOL & wSOL = 9**, **USDC & USDT = 6**. Canonical mints: SOL `So11111111111111111111111111111111111111112`, USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`.
- Convert human → raw: `raw = Math.round(human * 10 ** decimals)`. Examples: `1 SOL → 1_000_000_000`, `100 USDC → 100_000_000`. `slippageBps` is basis points: `0.5% = 50`, `1% = 100`.
- **Read decimals per-mint on-chain** with `getMint(connection, mintPubkey)` from `@solana/spl-token` — never hardcode (decimals vary by token), and do **not** call the Price API just to discover decimals.

## Intent Router (first step)

| User intent | API family | First action |
|---|---|---|
| Swap/quote | [Swap](#swap) | `GET /swap/v2/order` -> sign -> `POST /swap/v2/execute` |
| Lend/earn/yield | [Lend](#lend) | `POST /lend/v1/earn/deposit` or `/withdraw` |
| Borrow (collateralised) | [Lend](#lend) | `GET /lend/v1/borrow/vaults` -> `POST /lend/v1/borrow/operate` -> sign -> [send](#sending-transactions) |
| Leverage/perps | [Perps](#perps) | On-chain via Anchor IDL (no REST API yet) |
| Limit orders | [Trigger](#trigger-limit-orders) | JWT auth -> `POST /trigger/v2/orders/price` |
| DCA/recurring buys | [DCA (Trigger V2)](#dca-trigger-v2) | JWT auth -> `POST /trigger/v2/deposit/craft` (`orderType: "dca"`) -> sign -> `POST /trigger/v2/orders/dca` |
| Token search | [Tokens](#tokens) | `GET /tokens/v2/search?query={mint}` |
| Token verification/metadata update | Use `jupiter-vrfd` skill | Defer — not handled by this skill |
| Price lookup | [Price](#price) | `GET /price/v3?ids={mints}` |
| Prediction market integration | [Prediction Markets](#prediction-markets) | `GET /prediction/v1/events` -> `POST /prediction/v1/orders` |
| Invite send/clawback | [Send](#send) | `POST /send/v1/craft-send` -> sign -> [send](#sending-transactions) |
| Token creation/fees | [Studio](#studio) | `POST /studio/v1/dbc-pool/create-tx` -> upload -> submit |
| Vesting/distribution | [Lock](#lock) | On-chain program `LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn` |
| DEX/RFQ integration | [Routing](#routing) | Choose DEX (AMM trait) vs RFQ (webhook) path |

## API Playbooks

Use each block as a minimal execution contract. Fetch the linked refs for full request/response shapes, TypeScript interfaces, and parameter details.

### Swap

- **Base URL**: `https://api.jup.ag/swap/v2`
- **Triggers**: `swap`, `quote`, `gasless`, `best route`
- **Fee**: Variable by pair — 0 bps (Jupiter tokens/pegged), 2 bps (SOL-Stable), 5 bps (LST-Stable), 10 bps (most pairs), 50 bps (tokens < 24h). Referral fees: 50-255 bps (Jupiter retains 20%).
- **Rate Limit**: Fixed RPS per plan on a 60-second sliding window. `/execute` has its own bucket, separate from the main limit (see [Rate Limits](#rate-limits))
- **Endpoints**: `/order` (GET), `/execute` (POST), `/build` (GET, Metis-only raw instructions)
- **Quote vs. execute**: For a read-only quote/price **preview**, call `GET /order` and **omit `taker`** — the response `transaction` is `null` and you read `outAmount`, `routePlan[].swapInfo.label`, and price-impact fields. Pass `taker` (then sign + `POST /execute`) only when you actually intend to swap. There is no separate quote endpoint — `/swap/v1/quote` is **deprecated**; use `/swap/v2/order` for quotes too.
- **Routing**: 4 routers compete — Metis (`metis`), JupiterZ (`jupiterz`), Dflow (`dflow`), OKX (`okx`). The `router` response field returns one of these values. `swapType` is `aggregator` (Metis, Dflow, or OKX) or `rfq` (JupiterZ). Response `mode` field: `"ultra"` (all routers, default params) or `"manual"` (restricted by optional params). `/build` uses Metis only.
- **Gasless**: Three paths — automatic (Jupiter-covered), JupiterZ (MM-covered), integrator-payer (`payer` param; Metis and JupiterZ still compete, Dflow and OKX are disabled). Eligibility varies by balance, trade size, and parameters used. See [Gasless docs](https://developers.jup.ag/docs/swap/advanced/gasless.md) for current thresholds and disqualifying params.
- **Gotchas**:
  - Sign and submit as soon as you receive the order. Aggregator routes (Metis, Dflow, OKX) expire at `lastValidBlockHeight`; RFQ routes (JupiterZ) expire at `expireAt`, which is typically shorter. Transactions are immutable after receipt.
  - `/order` can quote a price but fail to build a transaction: `transaction` is then `""` (empty string) and `errorCode` + `errorMessage` explain why. Check `!order.transaction` and match on `router` + `errorCode` (codes differ per router); do not match on `errorMessage` text. `transaction` is `null` only when `taker` is omitted.
  - Split order/execute in code and logging. Re-quote before execution when conditions may have changed.
  - Routing impact of optional params: `referralAccount` + `referralFee` restrict nothing (all four routers remain); `payer` (integrator gasless, set to a wallet other than `taker`) and `receiver` each disable Dflow and OKX, while Metis and JupiterZ still compete; `excludeRouters=jupiterz` disables JupiterZ only. `receiver` must differ from `taker`.
  - `/build` transactions cannot use `/execute`. Simulate, then send them with `sendTransaction` on `https://solana.mainnet.jup.ag` (see [Sending Transactions](#sending-transactions)) or your own RPC.
- **Migrating from an older integration?** Use the `jupiter-swap-migration` skill.
- Refs: [Overview](https://developers.jup.ag/docs/swap/index.md) | [Order & Execute](https://developers.jup.ag/docs/swap/order-and-execute.md) | [Build](https://developers.jup.ag/docs/swap/build/index.md) | [Gasless](https://developers.jup.ag/docs/swap/advanced/gasless.md) | [Migration](https://developers.jup.ag/docs/swap/migration/ultra-to-order.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/swap/v2/swap.yaml)

  Fees are documented inline on the Order & Execute and Build pages; router competition and the parameter routing-impact matrix are on the Overview and Order & Execute pages.

Common error codes returned by `/swap/v2/execute` with recommended actions:

| Code | Category | Meaning | Retryable | Action |
|------|----------|---------|-----------|--------|
| `0` | Success | Transaction confirmed | — | — |
| `-1` | Execute | Missing/expired cached order | Yes | Re-quote and retry |
| `-2` | Execute | Invalid signed transaction | No | Fix transaction signing |
| `-3` | Execute | Invalid message bytes | No | Fix serialization |
| `-1000` | Aggregator | Failed landing attempt | Yes | Re-quote with adjusted params |
| `-1001` | Aggregator | Unknown error | Yes | Retry with backoff |
| `-1002` | Aggregator | Invalid transaction | No | Fix transaction construction |
| `-1003` | Aggregator | Transaction not fully signed | No | Ensure all required signers |
| `-1004` | Aggregator | Invalid block height | Yes | Re-quote (stale blockhash) |
| `-1005` | Aggregator | Transaction expired before it landed (blockhash expired, usually signed too late) | Yes | Re-quote, sign immediately, retry |
| `-2000` | RFQ | Failed landing | Yes | Re-quote and retry |
| `-2001` | RFQ | Unknown error | Yes | Retry with backoff |
| `-2002` | RFQ | Invalid payload | No | Fix request payload |
| `-2003` | RFQ | Quote expired | Yes | Re-quote and retry |
| `-2004` | RFQ | Swap rejected | Yes | Re-quote, possibly different route |
| `429` | Rate limit | Rate limited (HTTP status) | Yes | Wait until `x-ratelimit-reset`, then retry |

On success, `/execute` returns `{ status: "Success", code: 0, signature, inputAmountResult, outputAmountResult, slot, totalInputAmount, totalOutputAmount }`. On failure it returns `status: "Failed"` with a non-zero `code` and an `error` string. `inputAmountResult`/`outputAmountResult` are the actual on-chain amounts; reconcile against your quote.


---

### Lend

- **Base URL**: `https://api.jup.ag/lend/v1`
- **Triggers**: `lend`, `borrow`, `earn`, `liquidation`
- **Programs**: Earn `jup3YeL8QhtSx1e253b2FDvsMNC87fDrgQZivbrndc9`, Borrow `jupr81YtYssSyPt8jbnGuiWon5f6x9TcDEFxYe3Bdzi`
- **SDK**: `@jup-ag/lend` (TypeScript)
- **Earn endpoints**: `/earn/deposit` (POST), `/earn/withdraw` (POST), `/earn/mint` (POST), `/earn/redeem` (POST), `/earn/deposit-instructions` (POST), `/earn/withdraw-instructions` (POST), `/earn/tokens` (GET), `/earn/positions` (GET), `/earn/earnings` (GET)
- **Borrow endpoints** (Beta): `/borrow/vaults` (GET), `/borrow/positions` (GET, comma-separated `users`), `/borrow/operate` (POST, unsigned transaction), `/borrow/operate-instructions` (POST, instructions + address lookup tables). All accept optional `market`: `main` (default) or `ethena`.
- **Borrow `operate`**: One call creates a position, deposits collateral, borrows, repays, or withdraws, driven by signed `colAmount` / `debtAmount` strings in base units (positive = deposit/borrow, negative = withdraw/repay). `positionId: 0` creates a new position NFT (returned as `nftId`). Repay-all / withdraw-all use the `MIN_I128` sentinel. WSOL-collateral vaults require pre-wrapped SOL.
- **Gotchas**: `/earn/deposit` credits the wallet's jlToken account but does not create it, so a wallet's first deposit fails with `AccountNotInitialized` (3012) until that account exists ([example](./examples/lend.md)). Recompute account state before each state-changing action. Encode risk checks (health factors, liquidation boundaries) as preconditions. All Earn deposit/withdraw/mint/redeem and Borrow `operate` return base64 unsigned `VersionedTransaction`.
- **For SDK-level integration** with `@jup-ag/lend` and `@jup-ag/lend-read`, use the `jupiter-lend` skill.
- Refs: [Overview](https://developers.jup.ag/docs/lend/index.md) | [Earn](https://developers.jup.ag/docs/lend/earn.md) | [Borrow API](https://developers.jup.ag/docs/lend/borrow/api.md) | [SDK](https://developers.jup.ag/docs/lend/api-vs-sdk.md) | [OpenAPI (Earn)](https://developers.jup.ag/docs/openapi-spec/lend/lend.yaml) | [OpenAPI (Borrow)](https://developers.jup.ag/docs/openapi-spec/lend/borrow.yaml)

---

### Perps

- **Status**: API is **work-in-progress**. No REST endpoints yet. Interact on-chain via Anchor IDL.
- **Triggers**: `perps`, `leverage`, `long`, `short`, `position`
- **Community SDK**: [github.com/julianfssen/jupiter-perps-anchor-idl-parsing](https://github.com/julianfssen/jupiter-perps-anchor-idl-parsing)
- **Gotchas**: Max 9 simultaneous positions: 3 long (SOL, wETH, wBTC) + 6 short (3 tokens x 2 collateral USDC/USDT). Validate margin/leverage against account model.
- Refs: [Overview](https://developers.jup.ag/docs/perps/index.md) | [Position account](https://developers.jup.ag/docs/perps/position-account.md) | [Position request](https://developers.jup.ag/docs/perps/position-request-account.md)

---

### Trigger (Limit Orders)

- **Base URL**: `https://api.jup.ag/trigger/v2`
- **Triggers**: `limit order`, `trigger`, `price condition`
- **Min order**: 10 USD equivalent
- **Auth**: Dual-auth — `x-api-key` + `Authorization: Bearer <accessToken>` (authenticated endpoints). Challenge-response: `POST /auth/challenge` → sign challenge with wallet → `POST /auth/verify` with `authMode: "access_refresh"` → receive `accessToken` (15 min), `refreshToken`, `expiresAt`. Before `expiresAt`, `POST /auth/refresh` with `{ refreshToken }`; it **rotates** the refresh token, so replace both stored tokens. On a `401` from a protected route, refresh once and retry; if `/refresh` itself returns `401`, start a new challenge. `access_only` (single 24h `token`, the default when `authMode` is omitted) is **deprecated** — always send `authMode: "access_refresh"`. Token expiry does NOT affect open orders — they continue executing.
- **Endpoints**: `/auth/challenge` (POST, body: `walletPubkey` + `type`), `/auth/verify` (POST, body: `type` + `walletPubkey` + base58 `signature` + `authMode`), `/auth/refresh` (POST, body: `refreshToken`), `/auth/logout` (POST, one session), `/auth/logout-all` (POST, every session for the wallet), `/vault` (GET), `/vault/register` (GET), `/deposit/craft` (POST), `/orders/price` (POST, create), `/orders/price/{orderId}` (PATCH, update), `/orders/price/cancel/{orderId}` (POST, initiates withdrawal), `/orders/price/confirm-cancel/{orderId}` (POST, submits signed withdrawal + `cancelRequestId`), `/orders/history` (GET, wallet implicit via JWT)
- **Order types**: `single` (one directional trigger), `oco` (take-profit + stop-loss pair), `otoco` (entry trigger + OCO). `triggerCondition`: `"above"` or `"below"`.
- **Architecture**: Off-chain custodial vault (Privy) per wallet. Orders invisible on-chain until execution — MEV-resistant. Triggers on USD price (not pool rate ratios). Partial fills supported.
- **Gotchas**:
  - Order creation is 3 steps — `GET /vault/register` (register if new; returns `409 "Vault already registered"` if it exists, which is fine), `POST /deposit/craft` (returns `transaction` + `requestId`; the body MUST include `orderType: "price"` and `orderSubType` (`single`/`oco`/`otoco`)), sign deposit tx, then `POST /orders/price` with `depositRequestId` + `depositSignedTx`.
  - Cancellation is two-step — `POST /orders/price/cancel/{orderId}` returns `transaction` + `requestId`; sign, then `POST /orders/price/confirm-cancel/{orderId}` with `signedTransaction` + `cancelRequestId`.
  - Create response field is `id` (not `orderId`); order history objects use `orderState`/`rawState` (no `status` field).
- Refs: [Overview](https://developers.jup.ag/docs/trigger/index.md) | [Authentication](https://developers.jup.ag/docs/trigger/authentication.md) | [Create order](https://developers.jup.ag/docs/trigger/create-order.md) | [Order history](https://developers.jup.ag/docs/trigger/order-history.md) | [Manage orders](https://developers.jup.ag/docs/trigger/manage-orders.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/trigger/v2/trigger.yaml)

---

### DCA (Trigger V2)

- **Base URL**: `https://api.jup.ag/trigger/v2` (same vault, auth, and deposit flow as [Trigger](#trigger-limit-orders))
- **Triggers**: `dca`, `recurring`, `scheduled swaps`, `accumulate`, `auto-buy`
- **Constraints**: At least 10 USD per round, `orderCount` ≥ 2, `intervalSeconds` 60 to 31,536,000, max 10 active DCA orders per wallet
- **Endpoints**: `/deposit/craft` (POST, `orderType: "dca"`, no `orderSubType`), `/orders/dca` (POST, create), `/orders/dca/cancel/{id}` (POST), `/orders/dca/confirm-cancel/{id}` (POST), `/orders/history/dca` (GET), `/orders/history/dca/{id}` (GET)
- **Order types** (create `orderType`): `time_based` (default) or `price_conditional` (rounds fill only while `triggerMint` USD price is within `[minPriceUsd, maxPriceUsd]`; `triggerMint` must be the volatile leg)
- **Gotchas**: DCA orders cannot be edited — cancel and create a new one. Cancelling returns the unfilled remainder; filled rounds are not reversed. Output from each round goes straight to the wallet.
- **Legacy Recurring V1** (`/recurring/v1`) is unmaintained and superseded by DCA (Trigger V2). Use it only to maintain an existing integration.
- Refs: [DCA](https://developers.jup.ag/docs/trigger/dca.md) | [Track DCA](https://developers.jup.ag/docs/trigger/dca-history.md) | [Cancel DCA](https://developers.jup.ag/docs/trigger/dca-cancel.md) | [Trigger overview (Recurring V1 vs DCA)](https://developers.jup.ag/docs/trigger/index.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/trigger/v2/trigger.yaml)

---

### Tokens

- **Base URL**: `https://api.jup.ag/tokens/v2`
- **Triggers**: `token metadata`, `token search`, `shield`
- **Endpoints**: `/search?query={q}` (GET, comma-separate mints, max 100), `/tag?query={tag}` (GET, `verified` or `lst`), `/{category}/{interval}` (GET, categories: `toporganicscore`, `toptraded`, `toptrending`; intervals: `5m`, `1h`, `6h`, `24h`), `/recent` (GET)
- **Gotchas**:
  - Use mint address as primary identity; treat symbol/name as convenience.
  - Primary trust signal is top-level `isVerified` (boolean) plus `organicScore` (0-100) and `organicScoreLabel` (`high`/`medium`/`low`).
  - Secondary risk flag: **`audit.isSus`** — a boolean present ONLY when `true` (a safe token has no `isSus` key at all), so check it defensively as `token.audit?.isSus === true`, never read it directly. Verified live on flagged tokens (dev holds ~100% of supply); those also carry `isVerified: null` and `organicScoreLabel: "low"`. Absence of `isSus` is NOT proof of safety — not all risky tokens carry the flag.
  - Other conditional `audit` fields the live API returns: `mintAuthorityDisabled`, `freezeAuthorityDisabled`, `topHoldersPercentage`, `devBalancePercentage`, `devMigrations`, `devMints` (all nullable, any may be absent; `devMigrations` is returned but missing from the current OpenAPI schema).
- Refs: [Overview](https://developers.jup.ag/docs/tokens/index.md) | [Token info v2](https://developers.jup.ag/docs/tokens/token-information.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/tokens/v2/tokens.yaml)

---

### Price

- **Base URL**: `https://api.jup.ag/price/v3`
- **Triggers**: `price`, `valuation`, `price feed`
- **Limit**: Max 50 mint IDs per request
- **Endpoints**: `/price/v3?ids={mints}` (GET, comma-separated)
- **Response**: keyed by mint, each value has `usdPrice`, `blockId`, `decimals`, `priceChange24h`, `liquidity`, `createdAt` (some tokens add conditional fields like `launchpad`, `stockData`, `scaledUiConfig`). Price API V3 has NO `confidenceLevel` field (that was V2).
- **Gotchas**: Tokens with unreliable pricing are omitted from the response entirely (not an error, no `null` placeholder). Fail closed when a requested mint is missing from the response for safety-sensitive actions. Use `blockId` to check price recency.
- Refs: [Overview](https://developers.jup.ag/docs/price/index.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/price/v3/price.yaml)

---

### Prediction Markets

- **Base URL**: `https://api.jup.ag/prediction/v1`
- **Status**: Beta (breaking changes possible)
- **Geo-restricted**: Buy orders from US, South Korea and Australia IPs are rejected with `unsupported_region`
- **Price convention**: 1,000,000 native units = $1.00 USD
- **Triggers**: `prediction markets`, `market odds`, `event market`
- **Deposit mints**: JupUSD (`JuprjznTrTSp2UFa3ZBUFgwdAmtZCq4MQCwysN55USD`), USDC
- **Min order**: $5 (5,000,000 native units)
- **Endpoints**: `/events` (GET, returns `{data, pagination}`), `/events/search` (GET), `/markets/{marketId}` (GET), `/orderbook/{marketId}` (GET, returns `{yes, no, yes_dollars, no_dollars}`), `/orders` (POST, requires `isBuy` boolean + `ownerPubkey`), `/orders/status/{orderPubkey}` (GET), `/positions` (GET, `?ownerPubkey=`), `/positions/{positionPubkey}` (DELETE), `/positions/{positionPubkey}/claim` (POST), `/history` (GET), `/leaderboards` (GET)
- **Gotchas**:
  - Check `position.claimable` before claiming. Winners get $1/contract.
  - Markets are FLAT — fields like `provider`, `marketId`, `result`, `resolveAt`, `outcomes`, `clobTokenIds` live at the top level, not nested under `metadata`.
  - Contracts are fractional: use `contractsMicro` (1,000,000 = 1 contract) or `contractsDecimal`, not the legacy whole-number `contracts`.
- Refs: [Overview](https://developers.jup.ag/docs/prediction/index.md) | [Events](https://developers.jup.ag/docs/prediction/events-and-markets.md) | [Positions](https://developers.jup.ag/docs/prediction/open-positions.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/prediction/prediction.yaml)

---

### Send

- **Base URL**: `https://api.jup.ag/send/v1`
- **Status**: Beta
- **Triggers**: `invite transfer`, `send`, `clawback`
- **Supported tokens**: SOL, USDC, memecoins
- **Endpoints**: `/craft-send` (POST), `/craft-clawback` (POST), `/pending-invites` (GET), `/invite-history` (GET)
- **Gotchas**: **Dual-sign requirement** — sender + recipient keypair (derived from invite code). Claims only via Jupiter Mobile (no API claiming). Never expose invite codes.
- Refs: [Overview](https://developers.jup.ag/docs/send/index.md) | [Invite code](https://developers.jup.ag/docs/send/invite-code.md) | [Craft send](https://developers.jup.ag/docs/send/craft-send.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/send/send.yaml)

---

### Studio

- **Base URL**: `https://api.jup.ag/studio/v1`
- **Status**: Beta
- **Triggers**: `create token`, `studio`, `claim fee`
- **Endpoints**: `/dbc-pool/create-tx` (POST), `/dbc-pool/submit` (POST, multipart/form-data), `/dbc-pool/addresses/{mint}` (GET), `/dbc/fee` (POST), `/dbc/fee/create-tx` (POST)
- **Flow**: create-tx -> upload image to presigned URL -> upload metadata to presigned URL -> sign -> submit via `/dbc-pool/submit`
- **Gotchas**: Must submit via `/dbc-pool/submit` (not externally) for token to get a Studio page on jup.ag. Error codes: `403` = not authorized for pool, `404` = proxy account not found.
- Refs: [Overview](https://developers.jup.ag/docs/studio/index.md) | [Create token](https://developers.jup.ag/docs/studio/create-token.md) | [Claim fee](https://developers.jup.ag/docs/studio/claim-fee.md) | [OpenAPI](https://developers.jup.ag/docs/openapi-spec/studio/studio.yaml)

---

### Lock

- **Program ID**: `LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn`
- **Triggers**: `vesting`, `distribution lock`, `unlock schedule`
- **Integration**: On-chain program only (no REST API)
- **Source**: [github.com/jup-ag/jup-lock](https://github.com/jup-ag/jup-lock)
- **UI**: [lock.jup.ag](https://lock.jup.ag/)
- **Security**: Audited by OtterSec and Sec3
- **Gotchas**: No REST API. Use instruction scripts from the repo's `cli/src/bin/instructions` directory.
- Refs: [Lock overview](https://developers.jup.ag/docs/lock/index.md)

---

### Routing

- **Triggers**: `dex integration`, `rfq integration`, `routing engine`
- **Engines**: On `/order`, Metis (Jupiter's onchain multi-hop routing; also the only engine behind `/build`), JupiterZ (RFQ market maker quotes), Dflow and OKX (third-party) compete for the best price.
- **DEX Integration** (into Metis): Prereqs: code health, security audit, traction. Implement the `Amm` trait from the `jupiter-amm-interface` crate and verify quote/on-chain parity with the test kit in the same repo, then submit for review. **Critical**: No network calls in implementation (accounts are pre-batched and cached). Source of truth: [github.com/jup-ag/jupiter-amm-interface](https://github.com/jup-ag/jupiter-amm-interface)
- **RFQ Integration** (JupiterZ, webhook V1): Market makers host `/jupiter/rfq/quote` (POST), `/jupiter/rfq/swap` (POST), `/jupiter/rfq/tokens` (GET, polled every 10 min), optional `/jupiter/rfq/permissioned-tokens` (GET). Reqs: fill at least 95% of won quotes, respond to quotes within 500 ms, 55s quote expiry. Toolkit: [github.com/jup-ag/rfq-webhook-toolkit](https://github.com/jup-ag/rfq-webhook-toolkit)
- **Market Listing**: Instant routing for tokens < 30 days old. Normal routing (checked every 30 min) requires < 30% loss on $500 round-trip OR < 20% price impact comparing $1k vs $500.
- Refs: [DEX integration](https://developers.jup.ag/docs/swap/routing/amm/integration.md) | [RFQ integration (V1)](https://developers.jup.ag/docs/swap/routing/rfq/v1/overview.md) | [RFQ quoting rules](https://developers.jup.ag/docs/swap/routing/rfq/v1/quoting.md) | [Market listing](https://developers.jup.ag/docs/swap/routing/amm/market-listing.md)

---

## Rate Limits

- **Model**: Fixed requests-per-second per plan tier, enforced on a **60-second sliding window**, per organisation (not per API key). Keyless requests (no `x-api-key`) get 0.5 RPS. Volume-based dynamic limits have been removed. See [Rate limits](https://developers.jup.ag/docs/portal/rate-limits.md) for current per-plan numbers.
- **Buckets**: Most requests (Swap, Price, Tokens, ...) share one main bucket. `POST /swap/v2/execute` has its own bucket, separate from the main limit.
- **Firewall**: Team firewall rules can add per-IP, per-key, or per-team limits on top of the plan limit, so a `429` can occur within plan quota.

**On HTTP 429**: Back off using the response headers, not `Retry-After`. `x-ratelimit-reset` is a Unix timestamp in **seconds** when one slot frees: wait `max(0, reset * 1000 - Date.now())` ms, then retry. `x-ratelimit-remaining` (signed, can be `0` or negative) and `x-ratelimit-current` let you slow down before hitting the limit. The headers appear only on `200` and `429` responses; when absent, fall back to a fixed delay. There is no extra lockout after a `429`. Spread requests instead of bursting.

## Production Hardening

1. **Auth**: Use an `x-api-key` in production (keyless is limited to 0.5 RPS). An invalid or unknown key returns `401`; a request with no key is treated as keyless.
2. **Timeouts**: 5s for quotes, 30s for executions, plus total operation timeout.
3. **Retries**: Only transient/network/rate-limit failures with exponential backoff + jitter.
4. **Freshness of orders**: Sign and `/execute` immediately after `/order`; an order is valid only until `lastValidBlockHeight` (aggregator) or `expireAt` (RFQ). On expiry (`-1`, `-1004`, `-1005`, `-2003`), re-quote instead of re-signing the old transaction.
5. **Validation**: Validate mint addresses, amount precision, and wallet ownership before calls.
6. **Safety**: Enforce slippage and max-amount guardrails from app config.
7. **Observability**: Log `requestId`, API family, endpoint, latency, status, and error code.
8. **UX resilience**: Return actionable states (`retry`, `adjust params`, `insufficient balance`, `rate limited`).
9. **Consistency**: Reconcile async states (submitted vs confirmed vs failed) before final user success.
10. **Freshness**: Re-fetch referenced docs when behavior differs from expected flow.

## Integration Best Practices

1. Start from the API-specific overview before coding endpoint calls.
2. Send `x-api-key` on every request in production (keyless works for prototyping at 0.5 RPS). Ref: [Portal setup](https://developers.jup.ag/docs/portal/setup.md)
3. Design retry logic around documented rate-limit behavior, not fixed assumptions. Ref: [Rate limits](https://developers.jup.ag/docs/portal/rate-limits.md)
4. Map all non-success responses to typed app errors using documented response semantics. Ref: [API responses](https://developers.jup.ag/docs/portal/responses.md)
5. For order-based products (Swap/Trigger), separate create/execute/retrieve phases in code and logs.
6. Treat network/service health as part of runtime behavior (degrade gracefully). Ref: [Status page](https://status.jup.ag/)

## Cross-Cutting Error Pattern

```typescript
interface JupiterResult<T> {
  ok: boolean;
  result?: T;
  error?: { code: string | number; message: string; retryable: boolean; waitMs?: number };
}

async function jupiterAction<T>(action: () => Promise<T>): Promise<JupiterResult<T>> {
  try {
    const result = await action();
    return { ok: true, result };
  } catch (error: any) {
    const code = error?.code ?? error?.status ?? 'UNKNOWN';

    // Rate limit — retry after x-ratelimit-reset (waitMs set by jupiterFetch)
    if (code === 429 || code === 'RATE_LIMITED') {
      return { ok: false, error: { code: 'RATE_LIMITED', message: 'Rate limited', retryable: true, waitMs: error?.waitMs } };
    }

    // Swap execute errors (negative codes)
    if (typeof code === 'number' && code < 0) {
      const retryable = [-1, -1000, -1001, -1004, -1005, -2000, -2001, -2003, -2004].includes(code);
      return { ok: false, error: { code, message: error?.error ?? 'Execute failed', retryable } };
    }

    // Program errors (positive codes like 6001 = slippage)
    if (typeof code === 'number' && code > 0) {
      return { ok: false, error: { code, message: error?.error ?? 'Program error', retryable: false } };
    }

    return { ok: false, error: { code, message: error?.message ?? 'UNKNOWN_ERROR', retryable: false } };
  }
}

async function withRetry<T>(action: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const result = await jupiterAction(action);
    if (result.ok) return result.result!;
    if (!result.error?.retryable || attempt === maxRetries) throw result.error;
    const delay = result.error?.waitMs ?? Math.min(1000 * 2 ** attempt + Math.random() * 500, 10000);
    await new Promise(r => setTimeout(r, delay));
  }
  throw new Error('Retry exhausted');
}
```


## Complete Working Examples

Production-ready code snippets. Each example uses the `jupiterFetch` helper from the sections above; apply `withRetry` around execute calls in production.

- [Swap: End-to-End](./examples/swap.md) — Order -> sign -> execute -> confirm flow
- [Lend: USDC Deposit](./examples/lend.md) — Deposit into Jupiter Lend earn pool
- [Trigger: Limit Order](./examples/trigger.md) — Create and execute a limit order
- [Price: Multi-Token Lookup](./examples/price.md) — Fetch prices with confidence filtering

## Fresh Context Policy

Always fetch the freshest context from referenced docs/specs before executing a playbook.

1. Resolve intent with `Intent Router`.
2. Before coding, fetch the playbook's linked refs (overview + API-specific docs).
3. If needed for validation or ambiguity, fetch the OpenAPI spec.
4. Treat fetched docs as source of truth over cached memory.
5. If fetched docs conflict with this file, follow fetched docs and note the mismatch.
6. If docs cannot be fetched, state that context is stale/unverified and continue with best-known guidance.
7. Keep auth invariant: send `x-api-key` on Jupiter REST endpoints in production (keyless is rate-limited to 0.5 RPS; not applicable to on-chain-only flows like Perps/Lock).

## Operational References

- [Portal setup](https://developers.jup.ag/docs/portal/setup.md) — API key configuration
- [Rate limits](https://developers.jup.ag/docs/portal/rate-limits.md) — Global rate limit policy
- [Swap overview](https://developers.jup.ag/docs/swap/index.md) — Router competition and parameter impact
- [API responses](https://developers.jup.ag/docs/portal/responses.md) — Response format standards
- [Swap order & execute](https://developers.jup.ag/docs/swap/order-and-execute.md) — Detailed error codes and response format
- [Status page](https://status.jup.ag/) — Service health
- [Documentation sitemap](https://developers.jup.ag/docs/llms.txt) — Full docs index
- [Tool Kits](https://developers.jup.ag/docs/tool-kits/plugin/index.md) — Plugin, Wallet Kit, Referral Program
