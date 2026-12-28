---
description: Use the live app, or reproduce a full circle on testnet with one command.
---

# Try it on testnet

Everything here runs against the deployed testnet contracts. Nothing needs to be taken on trust: each step below can be checked on a block explorer.

## Use the live app

**<https://openajo-app.vercel.app>**

Browsing circles and member reputation needs nothing. To start, join, contribute to or settle a circle, [set up Freighter on Testnet](guides/wallet.md) and fund it from Friendbot.

The live app runs without an indexer, so it reads circles straight from the contract. The circle list shows the newest 24. A circle's event timeline and the "value locked" and "paid out" totals need the indexer, so they do not appear there. Nobody runs an automatic settler for the live app; any member settles a due cycle with **Settle cycle**.

## Run a whole circle in one command

Needs Node 22+ and an internet connection. No keys, database or wallet.

```bash
git clone https://github.com/OGRoute/openajo-app
cd openajo-app
npm install
npm run demo
```

The demo creates three fresh accounts, funds them from Friendbot, creates a circle, has every member join, and then runs every cycle: all three contribute, then the cycle settles. It prints the hash and explorer link of all 15 transactions, writes `demo-receipt.json`, and fails unless the circle ends `Completed`. It takes about two minutes. Every call goes through the same `@openajo/sdk` functions the web app uses.

`DEMO_SIZE`, `DEMO_CONTRIBUTION` and `DEMO_DEPOSIT` change the circle; see the [app README](https://github.com/OGRoute/openajo-app#how-to-run).

The same demo runs daily in CI against testnet: [E2E workflow](https://github.com/OGRoute/openajo-app/actions/workflows/e2e.yml).

## A recorded run

Circle `#1` was run this way on 2026-12-28: three members, 15 transactions, ending `Completed`, with every member paid once and credited in the reputation contract.

| Step | Transaction |
| --- | --- |
| `create_circle` | [`9ecb88054a5f2ed9…`](https://stellar.expert/explorer/testnet/tx/9ecb88054a5f2ed9267854e77295cfd30d0f32c5a691ef19135189b284ade9f6) |
| `join` (B) | [`d65917fefaa536dd…`](https://stellar.expert/explorer/testnet/tx/d65917fefaa536dd6d573c6a47eade9a4c25ce68de94e7835ec5e4f183336289) |
| `join` (C) | [`32ea0a5e364f1cc4…`](https://stellar.expert/explorer/testnet/tx/32ea0a5e364f1cc47c6f74a49e08605a8c5923fa2cfdc44c4e5536e5f7259e37) |
| `settle_cycle` (cycle 1) | [`c3f83aaf388faa83…`](https://stellar.expert/explorer/testnet/tx/c3f83aaf388faa83a3e8ebbb0ade522d0660c95b0404dce88f698eb213006e1e) |
| `settle_cycle` (cycle 2) | [`b21d426e23a6d512…`](https://stellar.expert/explorer/testnet/tx/b21d426e23a6d5121a788092b38442167d266665d25c383b3a3bef1ad63a65f0) |
| `settle_cycle` (cycle 3, completes) | [`a246e5ca1f03171d…`](https://stellar.expert/explorer/testnet/tx/a246e5ca1f03171dea96d5d54f00eafa4e75fa74d373768464f277de5e471390) |

The nine `contribute` transactions are in the [full table in the app README](https://github.com/OGRoute/openajo-app#verify-it-on-chain) and in [`demo-receipt.json`](https://github.com/OGRoute/openajo-app/blob/main/demo-receipt.json).

## What is not built yet

* **Network:** testnet only; no mainnet deployment and no audit.
* **Token:** the app and demo use native XLM because Friendbot funds it. The contract accepts any Stellar Asset Contract, such as USDC, but USDC is not wired in.
* **Cash in and out:** there is no anchor (fiat on/off-ramp) integration.
* **Mobile:** web only.
* **Contracts:** the [contracts repo](https://github.com/OGRoute/openajo-contract) has newer features (templates, referrals, disputes) that are not deployed. These docs and the app describe the deployed interface.
