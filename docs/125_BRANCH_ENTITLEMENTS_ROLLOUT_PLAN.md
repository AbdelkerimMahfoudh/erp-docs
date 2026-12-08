# 125 — BRANCH_ENTITLEMENTS rollout plan (shadow → enforce)

Status: **plan only. Production stays `BRANCH_ENTITLEMENTS=shadow`.** Nothing here has been switched, deployed or run
against production. Written 2026-12-08 on backend `apple-iap` and mobile `apple-iap`.

Why it matters now: Apple purchases (docs/123) grant time **per store**. A Sandbox purchase on production grants only
the store's `sandbox_until` (0140). Under `shadow` the business-wide gate still decides, so neither shows up the way
the Plans screen describes until `enforce` is on (§3.3).

## 1. The two decisions

| | `shadow` (today) | `enforce` (proposed) |
|---|---|---|
| Read (GET) of a store | business-wide state (`canRead`), **except** a store never opened (`locked`) is refused | the store's own state (`branchCanRead`) |
| Read without a store | business-wide state | allowed if any store is neither `locked` nor `suspended` |
| Write | business-wide state (`canWrite`), **except** a `locked` store is refused | the store's own state, and every other store the request names (`branchCanWrite`) |
| A store with no entitlement row | follows the business | follows the business (`inherited`); the trial only for the first store |
| Refusal codes | `ENTITLEMENT_*` (business) or `BRANCH_LOCKED` | `BRANCH_LOCKED`, `BRANCH_ENTITLEMENT_WRITE_BLOCKED` (with `state`) |
| Logged | every write where the two differ (`branch-entitlement shadow:` warn line) | — |

Source: `src/entitlement/entitlement.interceptor.ts`, `branch-entitlement.service.ts`.

Note: shadow logs **writes only**. Read differences are never logged, which is why the comparison script (§2) exists.

## 2. Comparing them: `scripts/branch-entitlement-compare.ts`

For every store, the script puts the `shadow` decision beside the `enforce` decision and groups the differences.

- It needs `ENTITLEMENT_COMPARE_ON_COPY=1` and refuses under `NODE_ENV=production`.
- **Run it on a restored copy of the latest backup, never on production.** Reading a state can write: it rolls a trial
  end or records a grace decision that is due, just as any request does.

### 2.1 Local dev database (2026-12-08): fixture data, not production

362 businesses, 406 stores. **155 would change under `enforce`, and none would close a store that is open today:**

| Count | Today → enforce | Business | Store | Meaning |
|---:|---|---|---|---|
| 133 | closed → read+write | `trial_available` | `active` | Store paid or granted per store (0132 flows) while the business never started its trial. Shadow refuses it. |
| 15 | closed → read+write | `trial_available` | `trial_active` | The store's trial running while the business record says not started. |
| 3 | closed → read only | `trial_available` | `trial_expired` | Ended store trial: enforce lets the shop read its history. |
| 2 | closed → read only | `cancelled` | `expired` | Cancelled business: enforce lets it read, as an expired store may. |
| 2 | read only → read+write | `trial_expired` | `trial_active` | The store's own trial outlives the business record's. |

These databases are made by the test suites, so the numbers only show which **kinds** of difference exist. The
production numbers come from the copy (§5 step 1).

### 2.2 What to look for on the copy

- **Open → closed** (any row where enforce is stricter): a shop that works today and would stop. Each one needs a
  reason before switching. None on the dev database.
- **Closed → open**: access the shop has paid or been granted per store but cannot use under shadow. This is usually
  the point of enforcing. Check that each one is a real grant.
- Test businesses (`isTest`) are listed and marked, but must not decide the rollout.

## 3. Discrepancies found

1. **Per-store payments and grants are not honoured for reads under shadow** (rows 1–2 above). A store approved and
   paid through the 0132 flows, in a business whose own record is `trial_available`, is refused today.
2. **The trial is counted twice.** The business record and the first store's entitlement can disagree about whether
   the trial runs (rows 2 and 5). Enforce follows the store.
3. **Apple Sandbox access does nothing under shadow.** `sandbox_until` is read only by the branch rules. A review
   account whose business trial has ended gets no access from a Sandbox purchase until enforce is on. **So App Review
   on production needs `enforce`**, or a reviewer still inside the 7-day trial, which proves nothing about the purchase.
4. **Shadow never logs reads,** so "0 differences" in the production log (handoff, 2026-11-07) covers writes only, and
   there was no traffic then.

## 4. Compatibility with existing app builds

Test `__tests__/branch-enforce-compat.test.tsx` passes every refusal enforce can send (`BRANCH_LOCKED`;
`BRANCH_ENTITLEMENT_WRITE_BLOCKED` for `expired`, `trial_expired` and `suspended`) through the app's own
`toFriendlyError` and offline `classifyError`. Each was run on the source of the build in question (a temporary
worktree, with the same dependencies):

| Build | Source | Result |
|---|---|---|
| `apple-iap` branch | `eea3a27` + this work | **4/4 pass**: store's own words ("locked" / "ended"), not retried, offline kind `entitlement_blocked` |
| iOS 1.0 build 6 (App Store submission) | `5dcfb74` | **4/4 pass**: same (handling added in `cabc034`, 2026-11-06) |
| TestFlight builds 3–5 (external "Pilot shops") | `10a260e`, `8570ff6`, `a95e660` | **4/4 fail on wording**: shown as "You don't have permission" (`state.error.permission`). These builds predate `cabc034`. |

For builds 3–5 nothing breaks, but the words are wrong: a lapsed or locked store reads as a permission problem. Shadow
already sends `BRANCH_LOCKED` to them today; enforce adds `BRANCH_ENTITLEMENT_WRITE_BLOCKED`. **Before enforcing,
expire builds 3–5 in TestFlight** (or accept the wording for the pilot shops).

Android: no Play build exists yet, so there is nothing to check.

## 5. Rollout steps (each on the owner's go-ahead)

1. **Copy.** Restore the latest production backup to a scratch database (never production). Run
   `ENTITLEMENT_COMPARE_ON_COPY=1 npx ts-node scripts/branch-entitlement-compare.ts` against it. Review every
   open → closed row (expect none) and every closed → open row.
2. **Fix or accept** each difference: a data fix (per-store row) or a written acceptance. Re-run on a fresh copy.
3. **TestFlight.** Expire builds 3–5, or decide to accept their wording (§4).
4. **Staging.** Set `BRANCH_ENTITLEMENTS=enforce` on staging, run the entitlement, billing and platform suites and the
   per-store journeys (locked store, ended store, grace, Sandbox purchase, restore).
5. **Production.** Back up first. Set `BRANCH_ENTITLEMENTS=enforce` in `api.env` (keep the previous file), restart the
   API, smoke-test, and watch refusals by code for 24 hours.
   **Rollback:** set it back to `shadow` and restart. The setting is read per request and no data changes, so rolling
   back is immediate and loses nothing.
6. Only then submit an App Store build that sells per-store time (docs/123 §9).

## 6. Still open (not part of this plan)

Pricing (D2), seat duration (D3) and refund policy (D5) are unresolved. None of them changes the comparison above.
