# SynapsVault Contracts — Interface Reference

This document is the source-of-truth reference for the public interface,
storage layout, events and error codes of each contract in this workspace.
Keep it in sync with the code: any change to a contract's public interface,
storage or error codes must update this file in the same pull request.

- [Common conventions](#common-conventions)
  - [Upgrades and migration](#upgrades-and-migration)
  - [Access-control matrix](#access-control-matrix)
- [vault-registry](#vault-registry)
- [access-lease](#access-lease)
- [subscription](#subscription)

---

## Common conventions

| Topic | Convention |
|---|---|
| Amounts | `i128` USDC stroops (7 decimals). Always strictly positive. |
| Time | Ledger sequence numbers (`u32`). ~5 s per ledger, 17,280 ledgers ≈ 1 day. |
| Expiry boundary | `expires_at` is **exclusive**: a lease or subscription is valid while `expires_at > ledger.sequence()`. On the ledger whose sequence equals `expires_at` the grant is already expired. This applies uniformly to `access-lease` and `subscription`. |
| Admin | A single admin address held in instance storage, set once by `init`. In production this is the backend platform wallet. |
| `init` | One-time. A second call fails with `AlreadyInitialised` — it can never overwrite the admin. `init` does not require the admin's signature, so deploy and init in the same pipeline run. |
| Admin rotation | `set_admin(new_admin)` on `access-lease` and `subscription`, gated by the current admin. |
| Upgrades | `upgrade(new_wasm_hash)` — admin-only; storage is preserved. |
| Versioning | `get_version()` returns the version recorded at `init` (crate version); `is_compatible` differs between contracts — see [Version compatibility checks](#version-compatibility-checks). |
| Errors | Every fallible entrypoint returns `Result<_, Error>`. Codes are **per-contract and stable**: each contract has its own independent enum, codes are never renumbered, and the same concept may have a different code in different contracts. Never hard-code a numeric code across contracts — see [Error code numbering](#error-code-numbering). |
| Events | Defined as `#[contractevent]` types (so they appear in the contract spec and generated bindings). Topics start with a fixed symbol; data is a single value. Unit tests (`events_have_documented_shape`) pin the wire format. |
| Cross-contract calls | Contracts in this workspace are **independent**: none of them performs a cross-contract call to another SynapsVault contract. Each contract validates only its own inputs and trusts the admin/backend to supply consistent identifiers. See [Cross-contract trust model](#cross-contract-trust-model). |

### Roles

| Role | Capabilities |
|---|---|
| **Admin** | Initialise-time owner. Upgrades contracts, rotates itself, grants/extends/revokes leases, subscribes/renews subscribers. |
| **Creator** (`vault-registry`) | Registers resources and is the only one able to mutate them; may transfer ownership. |
| **Publisher** (`subscription`) | Creates and deactivates their own plans. |
| **Buyer / Subscriber** | Holds leases/subscriptions; a subscriber can cancel their own subscription. |
| **Anyone** | All read-only entrypoints (`get`, `list`, `is_valid`, `is_active`, …) are permissionless. |

### Access-control matrix

Every mutating entrypoint and the signer it requires. The full matrix with
corresponding test names — including tests for rejection of unauthorised
callers — lives in [`SECURITY_AUDIT.md` § 2](../SECURITY_AUDIT.md#2-access-control-matrix-verified-by-tests).

| Entrypoint | Required signer |
|---|---|
| `vault-registry::register` | `creator` |
| `vault-registry::set_price` / `update_metadata` / `set_tags` | Stored creator |
| `vault-registry::set_listed` / `delist` | Stored creator |
| `vault-registry::propose_transfer` | Stored creator |
| `vault-registry::accept_transfer` | Proposed new creator |
| `vault-registry::cancel_transfer` | Stored creator |
| `vault-registry::upgrade` / `migrate` | Admin |
| `access-lease::grant_lease` / `extend_lease` / `revoke_lease` / `revoke_leases` | Admin |
| `access-lease::set_admin` / `propose_admin` / `accept_admin` / `cancel_admin_proposal` | Current admin (or pending admin for `accept_admin`) |
| `access-lease::upgrade` / `migrate` | Admin |
| `subscription::subscribe` / `renew` | Admin |
| `subscription::create_plan` / `deactivate_plan` / `transfer_plan` | Publisher |
| `subscription::cancel` | Subscriber |
| `subscription::set_admin` / `upgrade` / `migrate` | Admin |
| `*::init` | None — see [SV-12](../SECURITY_AUDIT.md#1-findings) |
| All `get*` / `is_valid` / `is_active` / `list` reads | None (permissionless) |
| `access-lease::lease_status` / `check_leases` / `extend_instance_ttl` | None (permissionless) |
| `subscription::sub_status` / `check_subscriptions` | None (permissionless) |

### Version compatibility checks

`is_compatible` has the same name in every contract but answers a **different
question** in `vault-registry` than in `access-lease` and `subscription`. Do not
call them interchangeably.

| | `vault-registry` | `access-lease`, `subscription` |
|---|---|---|
| Signature | `is_compatible(version: String) -> bool` | `is_compatible() -> bool` |
| Input | A version string **supplied by the caller** | None — reads the version **stored in the contract** |
| Compared against | The running WASM's compile-time version | The running WASM's compile-time version |
| Rule | `major.minor` prefixes are equal (patch is ignored) | Exact string equality (`major.minor.patch`) |
| Returns `false` when | The input is empty, longer than 32 bytes, not of the form `X.Y.Z` with numeric components (e.g. `"0.1"`, `"0.1."`, `"0.1.2.3"`), or has a different `major.minor` | No version is stored (never initialised), or the stored version differs in any component |
| Question it answers | "Is a client/tool built against `version` compatible with this registry?" | "Does this deployment's stored state match the code now running?" |

Examples, assuming the compiled version is `0.2.1`:

| Call | Result |
|---|---|
| `vault-registry::is_compatible("0.2.0")` | `true` — same `0.2` |
| `vault-registry::is_compatible("0.3.0")` | `false` |
| `access-lease::is_compatible()` with stored `0.2.0` | `false` — patch differs |
| `access-lease::is_compatible()` with stored `0.2.1` | `true` |

How to use them:

- **vault-registry** — call it off-chain with the version your client, SDK or
  indexer was built for (for example the version recorded in
  `deployed/contract-ids.env`). It does not look at storage, does not depend
  on `init`, and is unaffected by `upgrade`/`migrate`.
- **access-lease / subscription** — call it after a deployment or upgrade to
  detect a stale deployment. It returns `false` right after `upgrade` (the
  stored version is not updated by `upgrade`) until the admin runs `migrate`,
  and `false` on a contract that was never initialised.

Because the rules differ, a patch-only upgrade makes `access-lease` and
`subscription` report `false` until `migrate` runs, while `vault-registry`
keeps accepting clients on the same `major.minor`.

### Error code numbering

Each contract defines its **own** `Error` enum. The numbering is intentionally
per-contract rather than shared: a contract's codes are part of its public
interface and are stable (never renumbered), so aligning them across contracts
would require a breaking renumbering of at least one contract. Codes are
therefore only meaningful relative to a specific contract — clients, SDKs and
indexers must map a code to a name using the table for the contract they are
calling, never assume a shared numbering, and never hard-code a numeric code
across contracts.

The same concept can have a different code in each contract. Shared concepts:

| Concept | vault-registry | access-lease | subscription |
|---|---|---|---|
| `AlreadyInitialised` | 8 | 7 | 9 |
| `NotInitialised` | 7 | 5 | 8 |
| `NotAdmin` | 6 (reserved) | 1 (reserved) | — |
| `NotFound` | 2 | — (uses `LeaseNotFound`) | 2 (`PlanNotFound`) |
| `InvalidPrice` | 3 | — | 7 |
| `InvalidResourceId` / `InvalidPlanId` | 10 (`InvalidResourceId`) | 9 (`InvalidResourceId`) | 12 (`InvalidPlanId`) |

New codes added in this release:

| Concept | access-lease | subscription |
|---|---|---|
| `BatchTooLarge` | 12 | 14 |
| `NoPendingProposal` | 13 | — |
| `AdminProposalExpired` | 14 | — |
| `AlreadyAdmin` | 15 | — |
| `AlreadyPendingAdmin` | 16 | — |

Notes:

- `NotAdmin` is reserved in `vault-registry` and `access-lease` and never
  returned: admin-gated entrypoints call `admin.require_auth()`, so a failed
  authorisation traps instead of returning a code. `subscription` has no
  `NotAdmin` variant.
- Codes are not contiguous: gaps (for example `access-lease` has no 7,
  `subscription` has no 1 or 11) are intentional and must not be filled in,
  because doing so would renumber nothing but would still change the enum's
  discriminants if variants were reordered. Treat the numbers as fixed.
- The per-contract tables in each [Errors](#vault-registry-errors) section are
  authoritative; this table is a cross-reference only.

### Cross-contract trust model

SynapsVault contracts are deployed and operated as a set but are **not wired
together on-chain**. In particular, `access-lease` does **not** call
`vault-registry` to verify that a `resource_id` exists before granting a lease.

This is a deliberate decision, not an oversight:

- **Trusted admin.** `grant_lease` / `extend_lease` are admin-only. The admin is
  the backend platform wallet, which is the same actor that registers resources
  in `vault-registry`. It is expected to only grant leases for resources it has
  registered.
- **No coupling / no upgrade hazard.** A cross-contract call would hard-code the
  `vault-registry` contract id into `access-lease`, coupling their deployments
  and upgrade paths, and would add a re-entrancy / failure surface for a check
  that the trusted caller already guarantees.
- **Cheap off-chain verification.** Any party can independently confirm a
  resource exists via the permissionless `vault-registry::exists(id)` read, so
  the invariant is verifiable without an on-chain check.

Consequence: a lease may reference a `resource_id` that is not (or no longer)
registered. Consumers should treat `access-lease` as the authority on *lease*
existence and `vault-registry` as the authority on *resource* existence, and
check both when both matter.

### Upgrades and migration

All three contracts expose the same two admin-gated entrypoints for changing
code: `upgrade(new_wasm_hash)` and `migrate()`. Both require the stored admin's
signature and fail with `NotInitialised` before `init`.

**What `upgrade` does**

- Replaces the contract's WASM with `new_wasm_hash` (which must already be
  uploaded) via `update_current_contract`. The new code runs from the next
  invocation onwards; the rest of the `upgrade` call still runs the old code.
- Emits `("upgrade",)` with the new WASM hash.

**What `upgrade` preserves**

- The contract ID, so clients and the backend keep using the same address.
- All storage — instance, persistent and temporary — exactly as it was. That
  includes the admin, every resource, lease, plan and subscription, and the
  stored version string.
- Entry TTLs. `upgrade` does not extend the TTL of persistent entries.

**What `upgrade` does *not* do**

- **It does not update the stored version.** `get_version()` keeps returning
  the version written at `init` (or by the last `migrate`) until `migrate` is
  called. On `vault-registry`, `version()` already reports the new compiled
  version while `get_version()` still reports the old one.
- **It does not migrate data.** Stored values are decoded with the new code's
  types. A layout change to a stored type (for example adding, removing or
  reordering fields of `Resource`, `Lease`, `Plan` or `Subscription`, or
  changing a `DataKey` variant) makes existing entries unreadable, and calls
  that read them will trap. There is no automatic conversion.
- It does not re-run `init`, change the admin, or reset error codes.

**What `migrate` does**

- Writes the running WASM's compile-time version into the stored `Version`
  slot, so `get_version()` (and `is_compatible()`) reflect the new code, and
  extends the instance TTL.
- It is idempotent: calling it again just re-writes the same version.
- It does not transform any stored data. `access-lease` emits
  `("migrate",)` with the new version; `vault-registry` and `subscription`
  emit no event.

**Upgrade procedure**

1. Upload the new WASM and get its hash (see README → Upgrades).
2. Call `upgrade(new_wasm_hash)` as the admin.
3. Call `migrate()` as the admin, in a separate transaction, so the stored
   version matches the running code.
4. Check `get_version()` and read a few existing entries to confirm they still
   decode.

**Changing a stored type safely**

Because nothing is migrated automatically, a release that changes a stored
type must either keep the old encoding readable (for example by storing the
new shape under a new `DataKey` and falling back to the old key on read), or
ship explicit migration logic in the new WASM that rewrites old entries.
Test the upgrade against existing data on testnet before mainnet.

**Rolling back** is another `upgrade` to the previous WASM hash, followed by
`migrate`. It is only safe if the newer code has not written entries in a
layout the older code cannot decode.

---

## subscription

Recurring access plans. A publisher creates a `Plan`; the admin subscribes a
buyer to it, and the buyer can cancel. Payment happens off-contract (x402 +
USDC SAC); the contract records the entitlement window.

### Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> none
    none --> active : subscribe
    active --> active : renew
    active --> cancelled_but_active : cancel
    active --> expired : time passes
    cancelled_but_active --> expired : time passes
    expired --> active : renew
    expired --> active : subscribe (re-subscribe)
    cancelled_but_active --> active : subscribe (re-subscribe)
```

### Data

```rust
pub struct Plan {
    pub plan_id: String,
    pub publisher: Address,
    pub price_per_cycle: i128,
    pub active: bool,
}

pub struct Subscription {
    pub plan_id: String,
    pub subscriber: Address,
    pub started_at: u32,         // ledger of first subscribe
    pub current_period_end: u32, // exclusive
    pub cancelled: bool,
    pub total_renewals: u32,
}

/// Returned by sub_status and check_subscriptions.
pub enum SubStatus {
    Missing,       // no record for this pair
    Active(u32),   // live; value is ledgers until current_period_end
    Expired,       // record exists but current_period_end <= ledger.sequence()
}
```

A subscription is active iff it exists and `current_period_end > ledger.sequence()`.

| Constant | Value |
|---|---|
| `MAX_PLAN_ID_LEN` | 64 bytes |
| `MAX_BATCH_SIZE` | 50 |

### Functions

| Function | Auth | Returns | Errors |
|---|---|---|---|
| `init(admin)` | — (one-time) | `()` | `AlreadyInitialised` |
| `admin()` | — | `Address` | `NotInitialised` |
| `set_admin(new_admin)` | Admin | `()` | `NotInitialised`, `SameAdmin` |
| `create_plan(publisher, id, price, period_ledgers)` | `publisher` | `()` | `InvalidPrice`, `InvalidPeriod`, `AlreadyExists`, `InvalidPlanId` |
| `set_plan_price(id, new_price)` | Publisher | `()` | `InvalidPrice`, `NotFound` |
| `set_plan_active(id, active)` | Publisher | `()` | `NotFound` |
| `transfer_plan(id, new_publisher)` | Publisher | `()` | `NotFound` |
| `subscribe(plan_id, subscriber, payment_reference)` | Admin | `Subscription` | `NotInitialised`, `NotFound`, `PlanInactive`, `AlreadySubscribed` |
| `renew(plan_id, subscriber, payment_reference)` | Admin | `Subscription` | `NotInitialised`, `NotFound`, `PlanInactive`, `NotSubscribed` |
| `cancel(plan_id, subscriber)` | Subscriber | `()` | `NotSubscribed` |
| `is_active(plan_id, subscriber)` | — | `bool` | — |
| `get_subscription(plan_id, subscriber)` | — | `Subscription` (even if expired) | `NotSubscribed` |
| `get_plan(id)` | — | `Plan` | `NotFound` |
| `sub_status(plan_id, subscriber)` | — | `SubStatus` — `Missing`, `Active(remaining)`, or `Expired` | — |
| `check_subscriptions(queries)` | — | `Vec<SubStatus>` — index-aligned with input | `SubNotFound` (empty batch), `BatchTooLarge` (> `MAX_BATCH_SIZE`) |
| `get_version()` | — | `String` | — |
| `is_compatible()` | — | `bool` — stored version == compiled | — |
| `upgrade(new_wasm_hash)` | Admin | `()` | `NotInitialised` |
| `migrate()` | Admin | `()` — refreshes the stored version after `upgrade` | `NotInitialised` |

### Semantics

- `create_plan` rejects a zero price, zero period, and empty/>64 bytes plan ID.
- `subscribe` rejects a plan that is inactive and a subscriber that already has
  a subscription for the plan. The new window is `now + period_ledgers`.
  Requires a `payment_reference`.
- `renew` extends the subscription by `period_ledgers` from `max(expires_at, now)`.
  Requires a `payment_reference`.
  - While the subscription is still active (`expires_at > now`) the new expiry is
    `expires_at + period_ledgers`, so renewals stack without losing paid time.
  - After a lapse (`expires_at <= now`) the new expiry is `now + period_ledgers`,
    i.e. the window restarts from the current ledger.
  - **Gap is unbounded.** There is no cap on how long a subscription may sit
    expired before a renewal: a renewal after any gap (days, months, years)
    restarts a full `period_ledgers` window from `now`. This is intentional —
    the contract does not attempt to charge or back-fill for the lapsed period,
    and no retroactive access is granted. Callers that need to enforce a maximum
    grace window must do so off-contract before invoking `renew`.
  - Zero / overflowing extensions are rejected (`InvalidPeriod`).
- `cancel` marks the subscription cancelled. Access continues until `current_period_end`. Calling `cancel` a second time is a no-op (idempotent).

- **`sub_status`** returns a `SubStatus` enum with three variants:

  | Variant | Meaning | `remaining` |
  |---|---|---|
  | `Missing` | No record exists (never subscribed, or cancelled after expiry) | — |
  | `Active(remaining)` | Subscription is live; `remaining = current_period_end - ledger.sequence()` | > 0 |
  | `Expired` | Record exists but `current_period_end ≤ ledger.sequence()` | 0 |

  A cancelled-but-active subscription (cancelled flag set but period not yet elapsed) returns `Active` — the subscriber still has access until `current_period_end`. The persistent-entry TTL is extended when a record is found, matching `is_active` and `get_subscription`.

  *Expiry boundary:* `current_period_end == ledger.sequence()` returns `Expired`, not `Active` — consistent with the exclusive-boundary rule.

- **`check_subscriptions`** accepts a `Vec<(plan_id, subscriber)>` of up to `MAX_BATCH_SIZE` (50) queries and returns a `Vec<SubStatus>` that is index-aligned with the input. Missing entries return `Missing` rather than an error. An empty batch is rejected with `SubNotFound`; an oversized batch is rejected with `BatchTooLarge`. Both checks happen before any storage read. Callers with more than 50 pairs should paginate.

### Storage

| Key | Storage | Value | TTL |
|---|---|---|---|
| `Admin` | instance | `Address` | instance bumped to 90 days on admin calls |
| `Version` | instance | `String` | — |
| `Plan(id)` | persistent | `Plan` | bumped to 90 days on write |
| `Subscription(plan_id, subscriber)` | persistent | `Subscription` | bumped to 90 days on write |

### Events

| Topics | Data |
|---|---|
| `("init",)` | admin |
| `("setadmin",)` | new admin |
| `("plan", plan_id, publisher)` | price_per_cycle |
| `("setactive", id)` | active |
| `("subscribe", plan_id, subscriber)` | `(current_period_end, price, payment_reference)` |
| `("renew", plan_id, subscriber)` | `(current_period_end, price, payment_reference)` |
| `("cancel", plan_id, subscriber)` | `()` |
| `("upgrade",)` | new wasm hash |

### Errors

Codes are specific to this contract; see [Error code numbering](#error-code-numbering)
for how they compare with the other contracts.

| Code | Name | Meaning |
|---|---|---|
| 2 | `PlanNotFound` | No plan with `id`. |
| 3 | `PlanInactive` | Plan is deactivated. |
| 4 | `AlreadySubbed` | Subscriber already has a subscription for the plan. |
| 5 | `SubNotFound` | No subscription for the pair. |
| 6 | `Cancelled` | Subscription is already cancelled. |
| 7 | `InvalidPrice` | Price ≤ 0. |
| 8 | `NotInitialised` | Admin-only call before `init`. |
| 9 | `AlreadyInitialised` | `init` called twice. |
| 10 | `PlanExists` | Plan ID already registered. |
| 11 | `Overflow` | Reserved error discriminant for overflow. |
| 12 | `InvalidPlanId` | `plan_id` is empty or > 64 bytes. |
| 13 | `SameAdmin` | The new admin address is the same as the current admin address. |
| 14 | `BatchTooLarge` | `check_subscriptions` received more than `MAX_BATCH_SIZE` (50) pairs. |

### Compatibility with existing deployments

`sub_status` and `check_subscriptions` are **additive read-only entrypoints**.
They add no new storage keys and do not modify any existing entry. All existing
`Subscription` and `Plan` records are readable as-is; no migration is required.
The new `SubStatus` contracttype and `BatchTooLarge` error code (14) are purely
additive: older SDK-generated clients that do not know about them will simply
not call the new functions. The existing `is_active` entrypoint is unaffected.
