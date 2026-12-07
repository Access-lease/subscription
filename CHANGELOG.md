# Changelog

All notable changes to the SynapsVault contracts are documented here.

This file tracks **public-interface changes** (new / removed / renamed
entrypoints, changed argument types or return types), **storage-layout
changes** (new or removed `DataKey` variants, changed struct fields), and
**error-code changes** (new codes, renumbered codes, codes that change
meaning).  Internal refactors that do not affect the on-chain interface are
omitted.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`):
- **MAJOR** — breaking change (storage layout, removed entrypoint, renumbered
  error code, changed event shape).
- **MINOR** — backwards-compatible addition (new entrypoint, new event, new
  error code with a previously-unused discriminant).
- **PATCH** — bug fix or internal refactor with no observable interface change.

> **Note for maintainers:** every pull request that changes a contract's public
> interface, storage layout, events, or error codes **must** add an entry here
> and update `docs/CONTRACTS.md` in the same PR.  The CI `check-events` job
> enforces that `docs/CONTRACTS.md` event tables stay in sync with the source.

---

## [Unreleased]

### subscription

_No interface changes in this release._

---

## [0.1.0] — 2025-01-01

### subscription — 0.1.0

#### Added
- `init(admin)`, `admin()`, `set_admin(new_admin)`.
- `create_plan(publisher, plan_id, price_per_cycle)` / `get_plan(plan_id)` /
  `set_plan_active(plan_id, active)`.
- `subscribe(plan_id, subscriber, payment_reference)` /
  `renew(plan_id, subscriber, payment_reference)` /
  `cancel(plan_id, subscriber)`.
- `is_active(plan_id, subscriber)` /
  `get_subscription(plan_id, subscriber)`.
- `upgrade(new_wasm_hash)` / `migrate()` / `get_version()` /
  `is_compatible()`.

**Storage keys:** `Admin`, `Version`, `Plan(plan_id)`,
`Sub(plan_id, subscriber)`.

**Events:** `init`, `setadmin`, `plan`, `setactive`, `subscribe`, `renew`,
`cancel`, `upgrade`.

**Errors:**

| Code | Name |
|---|---|
| 2 | `PlanNotFound` |
| 3 | `PlanInactive` |
| 4 | `AlreadySubbed` |
| 5 | `SubNotFound` |
| 6 | `Cancelled` |
| 7 | `InvalidPrice` |
| 8 | `NotInitialised` |
| 9 | `AlreadyInitialised` |
| 10 | `PlanExists` |
| 11 | `Overflow` |
| 12 | `InvalidPlanId` |
| 13 | `SameAdmin` |

[Unreleased]: https://github.com/SynapsVault/contracts/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/SynapsVault/contracts/releases/tag/v0.1.0
