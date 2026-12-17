# Path 1: Ultra → Swap v2 `/order`

**Effort**: Minimal — only the base URL changes. Not a breaking change: the request parameters and response format are identical.

| Element | Before | After |
|---------|--------|-------|
| Base URL | `https://ultra-api.jup.ag` | `https://api.jup.ag/swap/v2` |
| Order endpoint | `GET /order` | `GET /order` (unchanged) |
| Execute endpoint | `POST /execute` | `POST /execute` (unchanged) |

## Before

```typescript
const BASE_URL = "https://ultra-api.jup.ag";

const order = await fetch(`${BASE_URL}/order?` + new URLSearchParams({
  inputMint: SOL_MINT,
  outputMint: USDC_MINT,
  amount: "100000000",
  taker: walletAddress,
}), { headers: { "x-api-key": API_KEY, "x-client-platform": "devtools.skills.jupiter-swap-migration" } }).then(r => r.json());

// ... sign transaction ...

const result = await fetch(`${BASE_URL}/execute`, {
  method: "POST",
  headers: { "Content-Type": "application/json", "x-api-key": API_KEY, "x-client-platform": "devtools.skills.jupiter-swap-migration" },
  body: JSON.stringify({ signedTransaction, requestId: order.requestId }),
}).then(r => r.json());
```

## After

```typescript
const BASE_URL = "https://api.jup.ag/swap/v2";  // ← only change

const order = await fetch(`${BASE_URL}/order?` + new URLSearchParams({
  inputMint: SOL_MINT,
  outputMint: USDC_MINT,
  amount: "100000000",
  taker: walletAddress,
}), { headers: { "x-api-key": API_KEY, "x-client-platform": "devtools.skills.jupiter-swap-migration" } }).then(r => r.json());

// ... sign transaction ...

const result = await fetch(`${BASE_URL}/execute`, {
  method: "POST",
  headers: { "Content-Type": "application/json", "x-api-key": API_KEY, "x-client-platform": "devtools.skills.jupiter-swap-migration" },
  body: JSON.stringify({ signedTransaction, requestId: order.requestId }),
}).then(r => r.json());
```

## Request and response

The request parameters and response format are identical to Ultra, so no field mapping is needed. Update the base URL and you are done. For the full `/order` and `/execute` field reference (for example `router`, `mode`, `feeBps`, `feeMint`, `inputAmountResult`, `outputAmountResult`), see [Order & Execute](https://developers.jup.ag/docs/swap/order-and-execute.md).
