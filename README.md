# @vektopay/bun-sdk

Bun SDK for Vektopay API (server-side). MVP: charges + checkout sessions + polling.

## Install

```bash
bun add @vektopay/bun-sdk
```

## Usage

```ts
import { VektopaySDK } from "@vektopay/bun-sdk";

const sdk = new VektopaySDK({
  apiKey: process.env.VEKTOPAY_API_KEY!,
  baseUrl: "https://api.vektopay.com",
});

const charge = await sdk.createCharge({
  customerId: "cust_123",
  cardId: "card_123",
  amount: 1000,
  currency: "BRL",
});
```

## Build

```bash
bun install
bun run build
```

## Notes
- Never expose your API key in the browser.
