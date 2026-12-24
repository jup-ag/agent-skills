# Lend: USDC Deposit Example

> **Prerequisites:** This example uses the `jupiterFetch` and `signAndSend` helpers
> and the `connection` defined in the **Developer Quickstart** section of the main `SKILL.md`.
> `jupiterFetch` prepends `https://api.jup.ag` to every path and attaches the
> `x-api-key` header automatically. `signAndSend` deserializes, signs, simulates and sends
> a base64-encoded `VersionedTransaction` through `https://solana.mainnet.jup.ag`.
> It also needs `@solana/spl-token`.
>
> The deposit transaction credits the wallet's jlToken account (the receipt token) but does not
> create it, so a wallet's first deposit fails with `AccountNotInitialized`. The example creates
> that account first when it is missing.

```typescript
import { Keypair, PublicKey, TransactionMessage, VersionedTransaction } from '@solana/web3.js';
import { createAssociatedTokenAccountIdempotentInstruction, getAssociatedTokenAddressSync } from '@solana/spl-token';
import bs58 from 'bs58';

// jupiterFetch<T>(path, init?), signAndSend(txBase64, wallet, connection, additionalSigners?)
// and connection (https://solana.mainnet.jup.ag with your API key) are defined in
// Developer Quickstart (SKILL.md).

const wallet = Keypair.fromSecretKey(bs58.decode(process.env.WALLET_PRIVATE_KEY!));

const USDC_MINT = 'EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v';

// Sign, simulate, send and confirm a base64 transaction
async function sendAndConfirm(txBase64: string): Promise<string> {
  // Fetch a blockhash first: it is at least as new as the one in the transaction, so confirming
  // against it can't give up while the transaction can still land
  const latestBlockhash = await connection.getLatestBlockhash();
  const signature = await signAndSend(txBase64, wallet, connection);

  // A transaction can pass simulation and still fail onchain, so check the confirmation too
  const confirmation = await connection.confirmTransaction({ signature, ...latestBlockhash }, 'confirmed');
  if (confirmation.value.err) {
    throw new Error(`Transaction ${signature} failed: ${JSON.stringify(confirmation.value.err)}`);
  }
  return signature;
}

// Create the wallet's jlToken account for this asset if it doesn't exist yet
async function ensureJlTokenAccount(asset: string): Promise<void> {
  const tokens = await jupiterFetch<{ address: string; assetAddress: string }[]>('/lend/v1/earn/tokens');
  const jlToken = tokens.find((t) => t.assetAddress === asset);
  if (!jlToken) throw new Error(`No Jupiter Lend Earn market for ${asset}`);

  const mint = new PublicKey(jlToken.address);
  const mintAccount = await connection.getAccountInfo(mint);
  if (!mintAccount) throw new Error(`jlToken mint ${jlToken.address} not found`);
  const tokenProgram = mintAccount.owner; // most jlTokens use the Token program, a few use Token-2022
  const jlTokenAccount = getAssociatedTokenAddressSync(mint, wallet.publicKey, false, tokenProgram);
  if (await connection.getAccountInfo(jlTokenAccount)) return;

  const { blockhash } = await connection.getLatestBlockhash();
  const message = new TransactionMessage({
    payerKey: wallet.publicKey,
    recentBlockhash: blockhash,
    instructions: [
      createAssociatedTokenAccountIdempotentInstruction(wallet.publicKey, jlTokenAccount, wallet.publicKey, mint, tokenProgram),
    ],
  }).compileToV0Message();
  await sendAndConfirm(Buffer.from(new VersionedTransaction(message).serialize()).toString('base64'));
}

async function depositToLend(amount: number, asset: string) {
  // 1. Make sure the wallet can receive the jlToken
  await ensureJlTokenAccount(asset);

  // 2. Get the deposit transaction
  const data = await jupiterFetch<{ transaction: string }>('/lend/v1/earn/deposit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      asset,
      signer: wallet.publicKey.toBase58(),
      amount: amount.toString(),
    }),
  });

  // 3. Sign, simulate, send and confirm it
  const signature = await sendAndConfirm(data.transaction);

  return { signature, explorerUrl: `https://solscan.io/tx/${signature}` };
}

// Usage: depositToLend(1_000_000_000, USDC_MINT) → deposits 1000 USDC (6 decimals)
```
