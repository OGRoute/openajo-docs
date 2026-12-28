# Local setup

You do not need every toolchain. Pick by what you are working on.

| Working on | You need |
| --- | --- |
| Web app, SDK, API routes | **Node 22** only (Next 16 needs 20.9 or newer; CI runs 22) |
| The Soroban contracts | Node + **Rust** + `wasm32v1-none` + **Stellar CLI** |
| The indexer | Node + **Postgres** |

## Quickest check: the demo

```bash
git clone https://github.com/OGRoute/openajo-app
cd openajo-app
npm install
npm run demo
```

Runs a full circle on testnet and prints every transaction hash. See [Try it on testnet](../try-it.md).

## Web app and SDK

```bash
npm run dev --workspace apps/web        # http://localhost:3000
```

That is enough to create, join, contribute to, and settle real circles against the deployed testnet contracts. No env file is needed: the app defaults to the testnet contracts. Copy `.env.example` to `apps/web/.env.local` only to override them.

The app works without the indexer. The circle list and counts are then read from the contract, and circle and member pages always read the chain. Only event history and the value-locked and paid-out totals need the indexer.

Run the tests (SDK and indexer):

```bash
npm test
```

## Indexer

Needs a Postgres database; the repo's `docker-compose.yml` starts one that matches `.env.example`.

```bash
docker compose up -d        # Postgres on :5432
cp .env.example indexer/.env
cd indexer
npx prisma migrate deploy
npm run dev                 # http://localhost:8080/health
```

`START_LEDGER` is optional. Unset, the indexer starts at the oldest ledger RPC still serves (about 7 days back); an older value is clamped into that window instead of failing. Leave `CRANK_SECRET` unset unless you want this instance auto-settling due circles.

## Contracts

```bash
git clone https://github.com/OGRoute/openajo-contract
cd openajo-contract
rustup target add wasm32v1-none
cargo test                                    # 30 tests
cargo build --target wasm32v1-none --release
```

Deploy your own instance to testnet (creates and funds an identity, deploys both contracts in dependency order, wires the reporter, prints the IDs):

```bash
./scripts/deploy.sh
```

Put the printed IDs into `apps/web/.env.local` and `indexer/.env`.

### Two toolchain traps

**Build target must be `wasm32v1-none`.** Current Rust emits post-MVP WebAssembly features on `wasm32-unknown-unknown` that the Soroban VM rejects at upload with `reference-types not enabled`. The workspace pins the correct target in `rust-toolchain.toml`.

**`ed25519-dalek` version conflict.** If `cargo test` fails compiling `soroban-env-host` with a `ChaCha20Rng: CryptoRng` trait error, pin it:

```bash
cargo update -p ed25519-dalek@3.0.0 --precise 2.2.0
```

The committed `Cargo.lock` already has this; you only need it if you regenerate the lockfile.

## Environment variables

| Variable | Used by | Notes |
| --- | --- | --- |
| `NEXT_PUBLIC_RPC_URL` | web | `https://soroban-testnet.stellar.org` |
| `NEXT_PUBLIC_NETWORK_PASSPHRASE` | web | `Test SDF Network ; September 2015` |
| `NEXT_PUBLIC_CIRCLE_CONTRACT_ID` | web | Deployed `circle` ID |
| `NEXT_PUBLIC_REPUTATION_CONTRACT_ID` | web | Deployed `reputation` ID |
| `NEXT_PUBLIC_TOKEN_ID` | web | SAC address; derive with `stellar contract id asset --asset native --network testnet` |
| `NEXT_PUBLIC_READ_SOURCE` | web | Any funded account ID; used as the source for read-only simulations. No secret. |
| `NEXT_PUBLIC_INDEXER_URL` | web | Indexer base URL. Optional; without it the app reads from the contract |
| `RPC_URL`, `NETWORK_PASSPHRASE`, `CIRCLE_CONTRACT_ID`, `REPUTATION_CONTRACT_ID`, `READ_SOURCE` | indexer | Same values, server-side |
| `DATABASE_URL` | indexer | Postgres connection string |
| `START_LEDGER` | indexer | Optional back-fill start; clamped into RPC retention |
| `CRANK_SECRET` | indexer | Optional `S…`; enables auto-settlement |
| `PORT` | indexer | Default `8080` |

The web variables all default to the testnet deployment when unset.

Never commit a secret. `.env*` files are gitignored; `.env.example` holds placeholders and public testnet values only.
