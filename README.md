# @furlpay/account-kit

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)

[![npm](https://img.shields.io/npm/v/%40furlpay%2Faccount-kit)](https://www.npmjs.com/package/@furlpay/account-kit)
[![CI](https://github.com/FurlPay/furlpay-account-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/FurlPay/furlpay-account-kit/actions)
[![license](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

Programmatic access to Furlpay's on-chain account layer: deploy [Safe](https://safe.global) smart accounts from passkey (WebAuthn) signers, configure gas-sponsoring Paymasters, and manage time-locked pre-authorization escrow holds — the primitive that makes hotel and fuel pre-auths work on self-custodial cards.

- ERC-4337 account abstraction with passkey owners (no seed phrases).
- Paymaster configuration: sponsor gas outright or bill it in USDC.
- Time-locked escrow holds that lock the exact pre-auth amount instead of freezing the whole account, and auto-release if unclaimed.
- Zero runtime dependencies. Node 18+. TypeScript types included.

## Installation

```bash
npm install @furlpay/account-kit
```

## Quickstart

```ts
import { AccountKit } from "@furlpay/account-kit";

const kit = new AccountKit({ chain: "base" });

// 1. Deploy a Safe owned by a passkey
const safe = await kit.deploySafe(
  [{ credentialId: "...", publicKey: "..." }], // WebAuthn signer(s)
  1                                             // threshold
);

// 2. Sponsor its gas in USDC
await kit.configurePaymaster(safe.address, { mode: "erc20", feeToken: "USDC" });

// 3. Place a pre-authorization hold (for example a hotel deposit)
const hold = await kit.escrow.create(safe.address, "0xMerchant", 150);
```

## API reference

### `new AccountKit(options)`

| Option | Type | Default | Description |
|---|---|---|---|
| `chain` | `"ethereum" \| "polygon" \| "base" \| "arbitrum" \| "gnosis"` | `"base"` | Target network. |
| `mock` | `boolean` | auto | Run without RPC credentials (deterministic responses) — the default until keys are configured. |

### `deploySafe(signers, threshold?)`

Deploys an ERC-4337 Safe smart account owned by the given passkey signers. Returns a `SafeAccount` with the deployed `address`, `owners`, `threshold`, and enabled modules.

### `configurePaymaster(safeAddress, config)`

Attaches a Paymaster policy to the account. `config.mode` is `"sponsor"` (platform pays gas) or `"erc20"` (gas billed in `config.feeToken`, for example USDC), so users never need the native token.

### `escrow`

Time-locked pre-authorization holds:

| Method | Description |
|---|---|
| `escrow.create(safe, merchant, amount)` | Lock `amount` for `merchant`; returns an `EscrowHold` (status `held`, expiry timestamp). |
| `escrow.capture(hold, finalAmount)` | Merchant captures up to the held amount; the remainder returns to the Safe. |
| `escrow.release(hold)` | Release the full hold back to the Safe. Unclaimed holds auto-release at expiry. |

## Types

`PasskeySigner`, `SafeAccount`, `PaymasterConfig`, `EscrowHold`, `AccountKitOptions`, and `Chain` are exported for downstream typing.

## Mock mode

Without RPC credentials the kit runs in deterministic mock mode — the full API surface works offline with realistic shapes, which is what the Furlpay sandbox uses. Live deployments inject their RPC/bundler configuration; the interface is identical.

## Related

- [furlpay-node](https://github.com/FurlPay/furlpay-node) — the Furlpay API SDK
- [furlpay-x402](https://github.com/FurlPay/furlpay-x402) — agentic pay-per-call payments
- [Documentation](https://furlpay.com/docs)

## Contributing and security

See [CONTRIBUTING.md](./CONTRIBUTING.md). Report vulnerabilities privately per [SECURITY.md](./SECURITY.md).

## License

MIT
