<div align="center">
  <h1>⬡ SynapsVault: Subscription</h1>
  <p><strong>Soroban smart contract on the Stellar network</strong></p>
  <p>
    <img src="https://img.shields.io/badge/soroban--sdk-v29-7D00FF" alt="soroban-sdk v29">
    <img src="https://img.shields.io/badge/Rust-1.91%2B-orange" alt="Rust">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
  </p>
</div>

---

Recurring 30-day subscription plans. Publishers define plans; the backend subscribes buyers and renews each cycle. Subscribers can self-cancel with access through the period end.

## Functions

| Function | Auth | Description |
|---|---|---|
| `init(admin)` | none (once) | Set admin at deploy |
| `set_admin(new_admin)` | Admin | Rotate admin |
| `create_plan(publisher, plan_id, price_per_cycle)` | Publisher | Define a plan (ids are unique) |
| `get_plan(plan_id)` | None | Read a plan |
| `set_plan_active(plan_id, active)` | Publisher | Open/close a plan to new subs |
| `subscribe(plan_id, subscriber, payment_reference)` | Admin | Start subscription |
| `renew(plan_id, subscriber, payment_reference)` | Admin | Add one billing cycle |
| `cancel(plan_id, subscriber)` | Subscriber | Self-cancel (access runs to period end) |
| `is_active(plan_id, subscriber)` | None | Check active status |
| `get_subscription(plan_id, subscriber)` | None | Full sub struct |
| `sub_status` / `check_subscriptions` | None | Status reads (batch max 50) |
| `upgrade(new_wasm_hash)` / `migrate` | Admin | Upgrade WASM / record schema version |

See [`docs/CONTRACTS.md`](docs/CONTRACTS.md) for the full interface reference, storage layout, events and error codes.

## Quick start

```bash
# Prerequisites: Rust 1.91+ (rust-toolchain.toml installs the wasm32v1-none target)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Stellar CLI v25.2+ (required to build contracts)
cargo install --locked stellar-cli

cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# Build WASM
stellar contract build
# Output: target/wasm32v1-none/release/subscription.wasm
```

> `soroban-sdk` 29 only builds contract WASM through `stellar contract build`, which targets `wasm32v1-none` and strips unused `contract-spec` entries. Plain `cargo build --target ...` fails on purpose.

## Deploy to Stellar testnet

```bash
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

stellar keys generate --global deployer
stellar keys fund deployer --network testnet

ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/subscription.wasm \
  --source-account deployer --network testnet)

# init is one-time; run it right after deploy.
stellar contract invoke --id "$ID" --source-account deployer --network testnet \
  -- init --admin <PLATFORM_ADMIN_ADDRESS>
```

## Upgrades

Storage is preserved across upgrades: upload the new WASM, then invoke `upgrade` on the existing contract instead of deploying a new instance. Call `migrate` afterwards so `get_version` reports the new code.

```bash
HASH=$(stellar contract upload \
  --wasm target/wasm32v1-none/release/subscription.wasm \
  --source-account mainnet-deployer --network mainnet)

stellar contract invoke --id <C_SUBSCRIPTION_ID> \
  --source-account <ADMIN> --network mainnet \
  -- upgrade --new_wasm_hash "$HASH"
```

## Billing cycle

One cycle is `CYCLE = 30 * DAY` ledgers (`DAY = 17_280` ledgers, ~5 s per ledger). The constant is public so off-chain clients can compute period ends without hardcoding it.

## Repository layout

| Path | Contents |
|---|---|
| `src/lib.rs` | Contract entrypoints and unit tests |
| `src/expiry_props.rs` | Expiry property tests |
| `common/` | Vendored `common` crate (state-schema version, TTL policy, shared helpers) |
| `docs/CONTRACTS.md` | Interface reference |

`common` is vendored rather than shared via git dependency so the repo builds and can be tagged independently. When changing it, apply the same change to the `vault-registry` and `access-lease` repos: the three copies must stay identical.

## Related repositories

| Repo | Description |
|---|---|
| `SynapsVault/vault-registry` | On-chain resource registry |
| `SynapsVault/access-lease` | Time-limited on-chain access grants |
| `SynapsVault/frontend` | React UI |
| `SynapsVault/backend` | Express API |

## License

MIT © 2025 Busiii-adetiba
