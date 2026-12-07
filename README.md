<div align="center">
  <h1>SynapsVault: Subscription Manager</h1>
  <p><strong>Recurring subscription plans on Soroban / Stellar</strong></p>
  <p>
    <img src="https://img.shields.io/badge/soroban--sdk-v29-7D00FF" alt="soroban-sdk v29">
    <img src="https://img.shields.io/badge/Rust-1.91%2B-orange" alt="Rust">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
  </p>
</div>

---

## Overview

`subscription` is the recurring-revenue side of SynapsVault. A publisher creates
a plan with a price per cycle, the backend subscribes a buyer once the first
payment clears, and every following cycle the backend renews on confirmation of
the next payment. Each cycle is 30 days, expressed as 17,280 ledgers per day.

The contract is a **billing ledger, not a payment processor**. It never moves
funds, never calls the USDC Stellar Asset Contract, and never stores card data.
It records who is entitled to what, until when, and which off-chain payment
produced each entitlement. Payment itself happens through x402 over USDC SAC,
off chain and before these entrypoints are called.

Two properties matter most:

1. **Access survives cancellation.** `cancel` sets a flag; it does not delete
   the record or shorten the period. The subscriber keeps access until
   `current_period_end`, matching how paid subscriptions are expected to behave.
2. **Expiry is exclusive.** A subscription is active while
   `current_period_end > ledger.sequence()`. On the ledger whose sequence equals
   `current_period_end` it is already expired, the same rule `access-lease` uses.

## Repository scope

This repository is one of three independent contract repositories split out of
the original `contracts` monorepo, alongside
[`vault-registry`](https://github.com/Access-lease/vault-registry) and
[`access-lease`](https://github.com/Access-lease/access-lease).

There are no cross-contract calls. A plan references no on-chain resource, and
`access-lease` does not consult this contract. Entitlement is decided by
whichever contract the caller talks to. See
[`docs/CONTRACTS.md`](docs/CONTRACTS.md) for the shared conventions and trust
model.

## Architecture

```
   publisher                       backend (admin)
      | create_plan /               | subscribe / renew
      | set_plan_active             | (after payment confirmation)
      v                             v
  +---------------------------------------------------+
  |                SubscriptionManager                |
  |---------------------------------------------------|
  | auth: publisher   auth: admin   auth: subscriber   |
  |---------------------------------------------------|
  | instance:   Admin, Version                        |
  | persistent: Plan(plan_id), Sub(plan_id, address)  |
  +---------------------------------------------------+
                              ^
                              | is_active / get_subscription / sub_status
                              | check_subscriptions   (permissionless)
                        gateway, indexers, frontend
```

Layers inside `src/lib.rs`:

1. **Types**: `Plan`, `Subscription`, `SubStatus`, `DataKey`, `Error`, events.
   These form the storage and wire ABI.
2. **Plan lifecycle**: `create_plan`, `set_plan_active`, `get_plan`.
3. **Subscription lifecycle**: `subscribe`, `renew`, `cancel`.
4. **Reads**: `is_active`, `get_subscription`, `sub_status`,
   `check_subscriptions`.
5. **Admin and code lifecycle**: `init`, `set_admin`, `upgrade`, `migrate`,
   `get_version`, `is_compatible`.

### Storage layout

| Key | Storage | Value | Notes |
|---|---|---|---|
| `DataKey::Admin` | instance | `Address` | Set by `init`; gates `subscribe` / `renew` |
| `DataKey::Version` | instance | `String` | Written by `init`, refreshed by `migrate` |
| `DataKey::Plan(plan_id)` | persistent | `Plan` | One entry per plan, created by its publisher |
| `DataKey::Sub(plan_id, subscriber)` | persistent | `Subscription` | One entry per pair |

### TTL policy

| Constant | Value | Purpose |
|---|---|---|
| `BUMP` | 365 days | Subscription records are long-lived billing anchors |
| `BUMP_THRESH` | 364 days | Bump only when an entry is close to archival |
| `CYCLE` | 30 days | Length of one billing period |
| `DAY` | 17,280 ledgers | About 5 seconds per ledger |

A full year of retention means an annual plan survives without renewal traffic,
and a quiet plan does not silently archive between billing cycles.

## Data model

```rust
pub struct Plan {
    pub plan_id: String,        // 1..=64 bytes
    pub publisher: Address,     // only address that can toggle the plan
    pub price_per_cycle: i128,  // USDC stroops (7 decimals), strictly positive
    pub active: bool,           // false blocks new subscriptions
}

pub struct Subscription {
    pub plan_id: String,
    pub subscriber: Address,
    pub started_at: u32,          // ledger of the current enrolment
    pub current_period_end: u32,  // exclusive expiry boundary
    pub cancelled: bool,          // access continues until current_period_end
    pub total_renewals: u32,      // saturating counter of renew calls
}

pub enum SubStatus {
    Missing,        // no record for this pair
    Active(u32),    // live; value is current_period_end - ledger.sequence()
    Expired,        // record exists, current_period_end <= ledger.sequence()
}
```

| Constant | Value | Meaning |
|---|---|---|
| `MAX_PLAN_ID_LEN` | 64 | Longer ids return `InvalidPlanId` |
| `MAX_PAYMENT_REFERENCE_LEN` | 64 | Opaque payment correlation token |
| `MAX_BATCH_SIZE` | 50 | Cap for `check_subscriptions` |

### Payment references

`subscribe` and `renew` take a `payment_reference: String`. It is emitted
verbatim in the event so an indexer can join the on-chain entitlement to the
off-chain payment. The contract never parses, compares or stores it.

- Format: 1 to 64 bytes of `[A-Za-z0-9_-]`, no padding, case-sensitive.
- Privacy: event data is public, so a reference must never contain names,
  emails, wallet addresses, PANs, secrets or anything else identifying the payer.
  Use a random or hashed token such as a UUID rendered as URL-safe base64, or a
  truncated `HMAC(server_key, payment_id)`.
- Uniqueness: one reference per payment attempt. Renewals carry a fresh
  reference for that cycle.

## Access control

| Entrypoint | Required signer |
|---|---|
| `init(admin)` | none, callable once |
| `create_plan`, `set_plan_active` | the plan's publisher |
| `subscribe`, `renew` | admin (backend, after payment confirmation) |
| `cancel` | the subscriber |
| `set_admin`, `upgrade`, `migrate` | admin |
| `get_plan`, `is_active`, `get_subscription`, `sub_status`, `check_subscriptions` | none |

## API reference

| Function | Returns | Errors |
|---|---|---|
| `init(admin)` | `()` | `AlreadyInitialised` |
| `admin()` | `Address` | `NotInitialised` |
| `set_admin(new_admin)` | `()` | `NotInitialised`, `SameAdmin` |
| `create_plan(publisher, plan_id, price_per_cycle)` | `()` | `InvalidPlanId`, `InvalidPrice`, `PlanExists` |
| `set_plan_active(plan_id, active)` | `()` (no-op when unchanged) | `PlanNotFound` |
| `get_plan(plan_id)` | `Plan` | `PlanNotFound` |
| `subscribe(plan_id, subscriber, payment_reference)` | `Subscription` | `NotInitialised`, `PlanNotFound`, `PlanInactive`, `AlreadySubbed`, `Overflow` |
| `renew(plan_id, subscriber, payment_reference)` | `Subscription` | `NotInitialised`, `PlanNotFound`, `SubNotFound`, `Overflow` |
| `cancel(plan_id, subscriber)` | `()` (idempotent) | `SubNotFound` |
| `is_active(plan_id, subscriber)` | `bool` | none |
| `get_subscription(plan_id, subscriber)` | `Subscription` | `SubNotFound` |
| `sub_status(plan_id, subscriber)` | `SubStatus` | none |
| `check_subscriptions(queries)` | `Vec<SubStatus>` | `SubNotFound` (empty batch), `BatchTooLarge` |
| `get_version()` | `String` | none |
| `is_compatible()` | `bool` | none |
| `upgrade(new_wasm_hash)` | `()` | `NotInitialised` |
| `migrate()` | `()` | `NotInitialised` |

Period arithmetic always adds to `max(current_period_end, ledger.sequence())`:

- resubscribing inside a paid window carries the remaining time over
- resubscribing after it lapsed starts a fresh cycle from the current ledger
- renewing late does not lose the gap, it extends from now
- `checked_add` overflow returns `Overflow` instead of wrapping

`check_subscriptions` is index aligned with its input: `result[i]` describes
`queries[i]`, and a missing record yields `SubStatus::Missing` rather than an
error, so a mixed batch never fails as a whole.

## Events

| Topic | Emitted by | Data |
|---|---|---|
| `init` | `init` | `admin` |
| `setadmin` | `set_admin` | `new_admin` |
| `plan` | `create_plan` | `plan_id`, `publisher`, `price_per_cycle` |
| `setactive` | `set_plan_active` | `plan_id`, `active` |
| `subscribe` | `subscribe` | `plan_id`, `subscriber`, `current_period_end`, `price`, `payment_reference` |
| `renew` | `renew` | `plan_id`, `subscriber`, `current_period_end`, `price`, `payment_reference` |
| `cancel` | `cancel` | `plan_id`, `subscriber` |
| `upgrade` | `upgrade` | `new_wasm_hash` |

`set_plan_active` emits nothing when the flag already matches the requested
value. `cancel` is idempotent and emits only on the first call.

## Error codes

| Code | Name | Meaning |
|---|---|---|
| 2 | `PlanNotFound` | No plan with that id, or empty batch |
| 3 | `PlanInactive` | Plan is deactivated |
| 4 | `AlreadySubbed` | A live subscription already exists |
| 5 | `SubNotFound` | No subscription for that pair |
| 6 | `Cancelled` | Reserved for cancelled-only operations |
| 7 | `InvalidPrice` | Price must be strictly positive |
| 8 | `NotInitialised` | `init` has not run |
| 9 | `AlreadyInitialised` | `init` already ran |
| 10 | `PlanExists` | Plan id already taken |
| 11 | `Overflow` | Period arithmetic overflowed `u32` |
| 12 | `InvalidPlanId` | Id empty or longer than 64 bytes |
| 13 | `SameAdmin` | New admin equals the current admin |
| 14 | `BatchTooLarge` | More than 50 pairs in one call |

Codes are pinned by `error_codes_are_stable`. Numbering is per-contract:
`AlreadyInitialised` is `9` here, `8` in `vault-registry` and `7` in
`access-lease`. Code `1` is intentionally absent: it was `NotAdmin` and is never
returned, because admin gating traps on a failed authorisation.

## Usage from Rust

```rust
use soroban_sdk::{Address, Env, String, vec};

let subs = SubscriptionManagerClient::new(&env, &subs_id);

// Publisher opens a plan at 5 USDC per 30-day cycle.
let plan_id = String::from_str(&env, "acme-corp/pro-api");
subs.create_plan(&publisher, &plan_id, &50_000_000i128);

// Backend enrols a subscriber after the first payment clears.
let reference = String::from_str(&env, "pay_9f2c1a7b4e8d4c3a");
let sub = subs.subscribe(&plan_id, &subscriber, &reference);
assert!(sub.current_period_end > env.ledger().sequence());

// Gateway gate before each response.
if !subs.is_active(&plan_id, &subscriber) {
    // deny
}

// Subscriber leaves, but keeps the paid window.
subs.cancel(&plan_id, &subscriber);
assert!(subs.is_active(&plan_id, &subscriber));

// One transaction, up to 50 pairs, index aligned with the input.
let queries = vec![
    &env,
    (plan_id.clone(), subscriber.clone()),
    (plan_id.clone(), other.clone()),
];
let statuses = subs.check_subscriptions(&queries);
```

## Usage from the Stellar CLI

```bash
SUBS=<C_SUBSCRIPTION_ID>

# Publisher creates a plan and signs.
stellar contract invoke --id "$SUBS" --source-account "$PUBLISHER" --network testnet \
  -- create_plan \
  --publisher "$PUBLISHER_ADDRESS" \
  --plan_id 'acme-corp/pro-api' \
  --price_per_cycle 50000000

# Backend subscribes a buyer after payment confirmation.
stellar contract invoke --id "$SUBS" --source-account "$ADMIN" --network testnet \
  -- subscribe \
  --plan_id 'acme-corp/pro-api' \
  --subscriber "$BUYER_ADDRESS" \
  --payment_reference 'pay_9f2c1a7b4e8d4c3a'

# Check entitlement. Reads are permissionless.
stellar contract invoke --id "$SUBS" --network testnet \
  -- sub_status \
  --plan_id 'acme-corp/pro-api' \
  --subscriber "$BUYER_ADDRESS"

# Renew on the next cycle with a fresh reference.
stellar contract invoke --id "$SUBS" --source-account "$ADMIN" --network testnet \
  -- renew \
  --plan_id 'acme-corp/pro-api' \
  --subscriber "$BUYER_ADDRESS" \
  --payment_reference 'pay_5b0e77c1d2a94f68'
```

## Repository layout

```
.
|-- src/
|   |-- lib.rs            types, plan and subscription lifecycle, reads
|   |-- expiry_props.rs   proptest properties for cycle arithmetic and events
|   `-- tests in lib.rs   status matrix, batch caps, idempotency, error codes
|-- common/               vendored shared crate: version + TTL helpers
|-- docs/CONTRACTS.md     interface, storage, events and error reference
|-- .github/workflows/    CI: fmt, clippy, tests, MSRV, audit, WASM build
|-- Cargo.toml            package + [workspace] members = ["common"]
|-- Makefile              build and test targets
`-- rust-toolchain.toml   pinned toolchain
```

`common` is vendored so this repository builds standalone. The same crate exists
in `vault-registry` and `access-lease`, and the three copies must stay identical.

## Build and test

```bash
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

stellar contract build
# -> target/wasm32v1-none/release/subscription.wasm
```

The suite covers the `SubStatus` matrix (missing, active, cancelled-but-active,
expired at the boundary), the batch size cap, idempotency of `cancel` and
`set_plan_active`, and proptest properties for cycle arithmetic. Event
assertions read the emitted topics back as XDR, because soroban-sdk only exposes
the events of the most recent invocation.

## Deploy and upgrade

```bash
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/subscription.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account deployer --network testnet \
  -- init --admin "$PLATFORM_ADMIN"

HASH=$(stellar contract upload \
  --wasm target/wasm32v1-none/release/subscription.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- upgrade --new_wasm_hash "$HASH"
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- migrate
```

Plans and subscriptions are preserved across upgrades. Changing the shape of
`Plan`, `Subscription` or `DataKey` makes existing entries unreadable by the new
code, so a release that does that must ship an explicit migration.

## Related repositories

| Repo | Description |
|---|---|
| [`Access-lease/vault-registry`](https://github.com/Access-lease/vault-registry) | Resource catalogue: ownership, price, metadata, tags |
| [`Access-lease/access-lease`](https://github.com/Access-lease/access-lease) | Time-limited on-chain access grants |

## License

MIT (c) 2025 Busiii-adetiba
