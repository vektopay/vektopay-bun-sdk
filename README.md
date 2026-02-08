# @vektopay/bun-sdk

Bun SDK for Vektopay API (server-side). Supports transactions (checkout), charges, checkout sessions, and charge status polling.

## Install

```bash
bun add @vektopay/bun-sdk
```

## Setup

```ts
import { VektopaySDK } from "@vektopay/bun-sdk";

const sdk = new VektopaySDK({
  apiKey: process.env.VEKTOPAY_API_KEY!,
  baseUrl: "https://api.vektopay.com",
});
```

## Create Transaction (API Checkout)

```ts
const transaction = await sdk.createTransaction({
  customerId: "cust_123",
  items: [{ priceId: "price_basic", quantity: 1 }],
  couponCode: "OFF10",
  paymentMethod: {
    type: "credit_card",
    token: "ev:tk_123",
    installments: 1,
  },
});
```

## Create Customer

Customers must exist before creating transactions or charges.

```ts
const customer = await sdk.createCustomer({
  merchantId: "mrc_123",
  externalId: "cust_ext_123",
  name: "Ana Silva",
  email: "ana@example.com",
  docType: "CPF",
  docNumber: "12345678901",
});
```

## Update Customer

```ts
const updated = await sdk.updateCustomer(customer.id, {
  name: "Ana Maria Silva",
  email: "ana.maria@example.com",
});
```

## Get Customer

```ts
const customerDetail = await sdk.getCustomer(customer.id);
```

## List Customers

```ts
const customers = await sdk.listCustomers({
  merchantId: "mrc_123",
  limit: 50,
  offset: 0,
});
```

## Delete Customer

```ts
const deleted = await sdk.deleteCustomer(customer.id);
```

## Create Charge (Card)

```ts
const charge = await sdk.createCharge({
  customerId: "cust_123",
  cardId: "card_123",
  amount: 1000,
  currency: "BRL",
  installments: 1,
});
```

## Create Checkout Session (Frontend)

```ts
const session = await sdk.createCheckoutSession({
  customerId: "cust_123",
  amount: 1000,
  currency: "BRL",
  successUrl: "https://example.com/success",
  cancelUrl: "https://example.com/cancel",
});
```

## Poll Charge Status

```ts
const status = await sdk.pollChargeStatus(charge.id, {
  intervalMs: 3000,
  timeoutMs: 120_000,
});
```

## Build

```bash
bun install
bun run build
```

## Notes
- Never expose your API key in the browser.
