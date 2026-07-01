# Furlpay Account Kit

[![npm](https://img.shields.io/badge/npm-%40furlpay%2Faccount--kit-cb3837)](https://www.npmjs.com/package/@furlpay/account-kit)
[![CI](https://github.com/FurlPay/furlpay-account-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/FurlPay/furlpay-account-kit/actions)
[![license](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

Furlpay's on-chain layer, open-sourced for auditability:

- **Safe smart accounts** deployed from Passkey (WebAuthn) signers
- **Paymaster** configuration — sponsor gas or bill it in USDC/EURC (ERC-4337)
- **Time-locked pre-authorization escrow** bindings (hold → capture/release),
  the primitive behind Furlpay's card pre-auths

## Install

```bash
npm install @furlpay/account-kit
```

## Quickstart

```ts
import { AccountKit } from "@furlpay/account-kit";

const kit = new AccountKit({ chain: "base", mock: true }); // mock: full lifecycle, no chain

const safe = await kit.deploySafe({ credentialId: "...", publicKey: "0x..." });
await kit.configurePaymaster({ mode: "erc20", feeToken: "USDC" });

const hold = await kit.escrow.hold({ merchant: "0x...", amount: 150 });
await kit.escrow.capture(hold.id, 120); // capture less than authorized
```

The `mock: true` provider exercises the full lifecycle without a chain — ideal
for CI and integration tests. Point `rpcUrl`/`bundlerUrl` at real infrastructure
to go live.

## License

MIT
