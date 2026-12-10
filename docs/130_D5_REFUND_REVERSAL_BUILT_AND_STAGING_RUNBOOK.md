# 130 — D5 Option 1 built, Sandbox production guard, and the staging deployment runbook (2026-12-10)

**Status:**
- Built on the `apple-iap` branches (backend migration 0143; mobile Plans).
- **Not deployed.** Staging deployment waits for your go-ahead (§4).
- Nothing submitted. Production accounts are unchanged, and production `BRANCH_ENTITLEMENTS` stays `shadow`.
- Real Apple purchases and email delivery remain **untested** until the journeys in docs/129 §2 and docs/127 §3
  actually run.

## 1. D5 Option 1 — as built

### 1.1 Rules

| Event | What happens | Where |
|---|---|---|
| **Refund** at `r`, Apple's `revocationDate`, exact to the millisecond | Every live piece of that purchase's store term is cut at `r`. A term not yet started loses all of it. The removed pieces become **gaps**; a gap reaching the paid end shortens the paid end instead. The removed duration is stored in ms (`apple_transactions.removed_ms`). Other terms keep their dates. | `refundTx`, `coverage-gaps.ts` `cut` and `addGaps` |
| **Reversal** at `v`, the moment the server processes it | Exactly `removed_ms` is restored from `v`: uncovered gaps after `v` first, in order, then after the paid end (or from `v`, if the end has passed). Stored as numbered segments of a new cycle (`apple_restored_segments`, unique on transaction + cycle + seq). | `reversalTx`, `fill` |
| **A gap, now** | The store is not paid. The state is `expired`, read-only, with no grace, because paid time resumes later. | `branchState` |
| **A payment during a gap** | Its months follow the last paid term and never overlap it. | `paidPeriodStart` |
| **A seat during or near a gap** | A seat term never crosses a gap: coverage for a seat ends at the first gap. | `coverageOf` |
| **Duplicate** | A refund acts only on a purchase that isn't refunded; a reversal only on one that is. | |
| **Concurrent** | The purchase row is locked (`FOR UPDATE`) and re-read, then the store's entitlement row is locked. | |
| **Out of order** | Apple's notification `signedDate` is kept (`last_event_at`). An event signed at or before the last one applied is `stale`, and ignored. A reversal that arrives before its refund is remembered, so the late refund is stale. | |
| **Several cycles** | Refund → reversal → refund… each refund cuts the current cycle's segments; each reversal restores into a new cycle. The total never grows. | |
| **Refunds recorded before 0143** | No `removed_ms`, so a reversal simply reinstates (nothing was cut). | |

### 1.2 What the Owner sees

- **Plans, store card.** Split coverage is listed range by range, never as one "Active until" across a gap:

  > Paid access is split by an Apple refund:
  > Paid: 30 Jan 2031 – 1 Feb 2031
  > Not paid: 1 Feb 2031 – 1 May 2031 (read-only)
  > Paid: 1 May 2031 – 1 Jun 2031

  The API field is `paidCoverage` on every store status (`/entitlement`, and the portal's `my-subscription` quote
  response `branches`).
- **Purchases list** (`GET billing/apple/transactions`): each purchase has `refundedAt`, `removedDays` and `restored[]`,
  the exact restored ranges.
- **Portal.** The server sends the same split `paidCoverage` to the portal. The portal's web front end is not in
  these two repositories, and `erp-control-web/` was left untouched. Its screen still needs the same range-by-range
  display.

### 1.3 Tests

**Unit (ran locally, pass):**
- `coverage-gaps.spec.ts`, 9 tests: E1, E2, last-term refund, the E5 month-end case, the E6 leap year, reversal
  after expiry, millisecond refund, a second cycle, the split display.
- `apple-purchase.spec.ts`: out-of-order and duplicate notifications, and the production guard.
- Mobile `store-coverage.test.ts`, 3 tests.

**Real MySQL** (`apple-purchase.mysql.spec.ts`, CI step 11), 6 tests:
- E1 exact dates, state before, inside and after the gap, the split `paidCoverage`, no seat across the gap, and a
  duplicate reversal;
- concurrent duplicate refunds and reversals act once;
- a second cycle with a Bankily payment in between: the payment keeps its dates, the total restored never grows;
- a reversal after another term has started;
- out-of-order notifications by signed date;
- production never grants paid time for Sandbox.

**Not covered:**
- A refund of a **seat** purchase still only marks it refunded; the seat stays until its end, as before. This is a
  separate decision.
- A console "extend" (`followCompanyTimelineTx`) takes the business period end, which a refund doesn't lower. An
  administrator extending a business could cover a gap. This is noted, not changed.

## 2. Sandbox can't become paid time on production

- **Before.** `grantMode` treated any server whose `APPLE_ENVIRONMENT` was not `Production` as staging. A production
  server with the variable missing or mistyped would have granted paid time for Sandbox purchases.
- **Now.** `sandboxGrantsPaid` requires `APP_ENV` ≠ `production`. The production compose file forces
  `APP_ENV: production` whatever the env file says.
  - On `APP_ENV=production`, a Sandbox purchase can only be refused, or granted capped Sandbox access, and only with
    `APPLE_ENVIRONMENT=Production` plus `APPLE_ACCEPT_SANDBOX=1`.
  - A production server whose `APPLE_ENVIRONMENT` isn't `Production` refuses every Apple purchase, rather than
    verifying against the wrong store.
- **Tests.**
  - Unit: every combination of `APPLE_ENVIRONMENT` (Sandbox, missing, wrong case, empty) and accept flag on
    production → refused.
  - MySQL: on `APP_ENV=production` with `APPLE_ENVIRONMENT=Sandbox`, a store purchase and a seat purchase are both
    rejected, `paid_until` is unchanged, and no period or seat is written.
  - Existing tests: the R1 suite checks a production Sandbox seat lives in capped Sandbox access with `sandbox=1` and
    `paid_until` untouched.
- The staging preflight still requires `APP_ENV=staging` and `APPLE_ENVIRONMENT=Sandbox`, and refuses
  `APPLE_ACCEPT_SANDBOX`.

## 3. Test-plan corrections (docs/129 updated)

1. **One administrator.** A single console administrator can open, confirm or refuse a proof. S5 uses that one
   account; the "second administrator" prerequisite is removed.
2. **Refund sheet target.**
   - Verified in the OpenIAP Apple source behind expo-iap: `beginRefundRequestIOS(sku)` uses the product's
     `latestTransaction`, and no refund call takes a transaction ID.
   - Plans now says, before the button, that Apple's form opens for the most recent purchase of that seat product and
     may not be the held one, and asks the Owner to check the date Apple shows.
   - Targeting the exact transaction would need a small native module calling StoreKit's
     `Transaction.beginRefundRequest(for:in:)`. That is a follow-up.

## 4. Staging deployment — prepared, **waiting for your go-ahead**

### 4.1 Prerequisites

| # | What | State |
|---|---|---|
| 1 | Host SSH access, with the host fingerprint verified in the hosting console before first connection (never disable host-key checking) | you |
| 2 | `STAGING_SECRETS_DIR` on the host (mode 600, outside the checkout), with `apple/` holding the App Store Connect key (`.p8`) and Apple root certificates (docs/128 §6) | you |
| 3 | `deploy/staging/stack.env` from `stack.env.example`; the API env file with `APP_ENV=staging`, `APPLE_ENVIRONMENT=Sandbox`, `APPLE_BUNDLE_ID`, `APPLE_APP_ID`, and `APPLE_SEATS_ENABLED=1` (staging only, for the device test). No `APPLE_ACCEPT_SANDBOX`. | you |
| 4 | The rotated Brevo key in the secrets directory only (not in any commit or log), and a verified sender domain | you |
| 5 | App Store Connect: the Sandbox notifications URL `https://staging-api.tsxmr.com/api/v1/billing/apple/notifications`, Sandbox testers (one with Interrupted Purchases on), products | you |
| 6 | Commit to deploy: the `apple-iap` head after CI passes (§5) | ready once CI passes |

### 4.2 Commands, on the staging host, in the checkout

```bash
git fetch origin && git checkout apple-iap && git pull --ff-only
git log -1 --format='%H %s'          # note the commit
deploy/staging/preflight.sh          # the API env against the staging policy; must print no failure
deploy/staging/deploy.sh             # build, backup, migrate 0139–0143, replace the API, smoke test
deploy/staging/smoke.sh              # again, on its own, if wanted
```

`deploy.sh` stops at the first failure. The running API is untouched if migration fails.

To roll back: `deploy/staging/rollback.sh`. The migrations are additive, so the previous image runs on the new schema.

### 4.3 After deployment, read-only checks

- `GET https://staging-api.tsxmr.com/api/v1/health` returns ready.
- In the database, as the read-only identity:
  - `SELECT migration_name FROM _prisma_migrations ORDER BY finished_at DESC LIMIT 5` lists 0143 first.
  - `SHOW TABLES LIKE 'branch_coverage_gaps'` returns one row.
- Then the device journey: docs/129 §2, S1–S9.

## 5. What ran, what did not

- **Ran.** Backend and mobile unit suites, type-checks, and the mobile bundle audit, locally. Backend and mobile CI
  run on push; the results are in the report for this commit.
- **Did not run.**
  - The MySQL tests locally (no disposable MySQL here); they run in CI.
  - Any real Apple purchase, refund or reversal.
  - Any email delivery.
  - Any deployment.
