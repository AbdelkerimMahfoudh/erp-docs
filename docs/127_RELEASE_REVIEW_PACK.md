# 127 — Release review pack (2026-12-09)

**Status:** for review. Nothing is deployed or submitted. The CI audit gate is **unchanged** until §1 is approved.
Background: docs/123 (IAP design), docs/125 (per-store rollout), docs/126 (preparation and CI).

## 1. Proposed exception: unzipper (FOR REVIEW: the gate is not changed yet)

### 1.1 What is excepted, exactly

| Field | Value |
|---|---|
| Advisory | **GHSA-2756-j7rr-9464** / CVE-2026-59972, high, published 2026-12-07 |
| Title | unzipper: Zip Slip arbitrary file write via sibling-prefix path validation bypass |
| Package and version | **unzipper 0.10.14**, the only copy (`node_modules/unzipper`), brought in by **exceljs 4.4.0** (`^0.10.11`) |
| Affected range | ≤ 0.12.3; patched in 0.12.4 |
| Affected functions | `unzipper.Extract` (`lib/extract.js:25`) and `Open.*(...).extract` (`lib/Open/directory.js:164`). Both write entries to disk after `extractPath.indexOf(opts.path) != 0`, a prefix check, so `/srv/out-evil` passes for `/srv/out`. |
| Second audit line | `exceljs` is reported high **only because of** unzipper. Its other parents (archiver, uuid) are moderate. |

### 1.2 Evidence that Dukan does not reach the affected functions

1. The only module in the installed tree that requires unzipper is exceljs's streaming reader
   (`exceljs/lib/stream/xlsx/workbook-reader.js`, and its `dist/es5` copy). It calls only
   `unzip.Parse({forceStream: true})` (line 82), which streams entries in memory. It never calls `Extract` or `Open`.
2. Dukan's code does not use that reader. `exceljs` is opened in exactly one module, `src/imports/sheet-reader.ts`,
   which calls `workbook.xlsx.load(buffer)`. That unzips with **jszip**, in memory, and runs only after
   `assertWorkbookUnpacksWithin` (the zip-bomb bound).
3. The other upload path, `src/receiving-files/xlsx-reader.ts`, uses **jszip** directly, with bounded inflation.
4. Neither path writes archive entries to disk, and nothing in `src/` imports unzipper.
5. Tested on 2026-12-09: `readSheet` read an EN/FR/AR workbook correctly on 0.10.14. The import and file-receiving
   specs pass (135 tests).
6. The fix is not compatible: overriding to unzipper 0.12.5 breaks exceljs's streaming reader
   (`Cannot read properties of undefined (reading 'sheets')`), while the same test passes on 0.10.14.

### 1.3 Regression check (written, uncommitted, passing locally: 5 tests)

`src/imports/unzipper-exposure.spec.ts` fails the unit job if any application module:
- imports `unzipper` (in any form);
- calls `Extract(`, `Open.file|url|s3|s3_v3|buffer|custom(`, or `.extract({ path: … })`;
- uses exceljs's streaming reader (`exceljs/lib/stream`, `stream.xlsx`, `WorkbookReader`);
- opens `exceljs` anywhere but `imports/sheet-reader.ts`, or stops using `xlsx.load` there.

A self-test proves each pattern catches a sample.

### 1.4 Proposed gate change (not applied)

Today the gate is `npm audit --omit=dev --audit-level=high` in `.github/workflows/security.yml`. The proposal replaces it
with `node scripts/audit-gate.js`, which reads `npm audit --omit=dev --json` and a reviewed file, `audit-exceptions.json`:

```json
[
  {
    "advisory": "GHSA-2756-j7rr-9464",
    "package": "unzipper",
    "version": "0.10.14",
    "via": "exceljs@4.4.0",
    "evidence": "docs/127 §1.2; regression check src/imports/unzipper-exposure.spec.ts",
    "reviewBy": "2027-03-09",
    "removeWhen": "exceljs ships a release whose unzipper is >= 0.12.4 and its streaming reader works, or exceljs is replaced"
  }
]
```

Gate rules:

- Any high or critical advisory **fails**, unless an entry matches its **advisory ID, package and installed version
  exactly**.
- `exceljs`'s derived high is allowed **only** while every high or critical item behind it is a matched exception.
  Any new advisory on exceljs, archiver or uuid still fails.
- An entry **fails** when its `reviewBy` date has passed, when the installed version differs (an upgrade has to be
  reviewed again), or when it no longer matches anything (stale entries are removed).
- Dev-only advisories are not in this gate today (`--omit=dev`), and the proposal doesn't change that. The
  @nestjs/cli findings stay as recorded in docs/126 §6.2.
- The script prints each exception it applied, so the CI log shows it on every run.

**Review date:** 2027-03-09 (three months).
**Removal condition:** as `removeWhen` says. Checking for a new exceljs release is part of the review.

## 2. Genuine Apple sandbox purchases: exact setup still needed

**Account (App Store Connect → Business):**
1. Sign the Paid Applications Agreement.
2. Complete tax forms and banking. Products cannot be fetched by StoreKit until this is active.
3. Optional: apply to the App Store Small Business Program (the 15% rate assumed in the prices below).

**App record:**
4. Bundle ID `mr.tsxmr.dukanerp`, with the In-App Purchase capability (on by default).
5. Note the app's Apple ID, the number under App Information. It goes in `APPLE_APP_APPLE_ID`.

**Products (In-App Purchases → Non-Renewing Subscription):** 12 IDs, which must match `src/billing/apple-products.ts`:

| Product ID | | | |
|---|---|---|---|
| `mr.tsxmr.dukanerp.store.electronics.1m` | `….store.electronics.3m` | `….store.electronics.12m` | |
| `mr.tsxmr.dukanerp.store.agent.1m` | `….store.agent.3m` | `….store.agent.12m` | |
| `mr.tsxmr.dukanerp.store.both.1m` | `….store.both.3m` | `….store.both.12m` | |
| `mr.tsxmr.dukanerp.seat.1m` | `….seat.3m` | `….seat.12m` | **hold until D3 is decided** |

6. For each product: reference name, price (D2), EN/FR/AR display name and description, and a review screenshot of
   the Plans screen. Add the 9 store products to the app version. The 3 seat products stay out of review.

**Server-to-server:**
7. App Store Server Notifications **Version 2**, with the same URL for Production and Sandbox:
   `https://<api host>/v1/billing/apple/notifications`.
8. Users and Access → Integrations → **In-App Purchase** key: download the `.p8` once and note the Issuer ID and Key ID.
   Store the `.p8` as a secret file (`APPLE_IAP_KEY_PATH`). It never goes into env text, a commit or chat.
9. Download Apple Root CA G3 into a folder (`APPLE_ROOT_CA_DIR`), so signed transactions can be verified.
10. Server environment: `APPLE_BUNDLE_ID=mr.tsxmr.dukanerp`, `APPLE_APP_APPLE_ID`, `APPLE_IAP_ISSUER_ID`,
    `APPLE_IAP_KEY_ID`, `APPLE_IAP_KEY_PATH`, `APPLE_ROOT_CA_DIR`, `APPLE_ENVIRONMENT` (`Sandbox` on staging), and
    `APPLE_ACCEPT_SANDBOX=1` only where App Review must be able to buy on production (capped by
    `APPLE_SANDBOX_MAX_DAYS`).

**Testers and builds:**
11. Users and Access → Sandbox → create Sandbox Apple Accounts, with the storefront set to Mauritania (and one
    other). Confirm the storefront currency.
12. A TestFlight build of mobile `apple-iap` (needs the expo-iap native module, so an EAS build, not Expo Go).

**Then the genuine tests (not yet run):**
- the device checklist (docs/126 §4);
- `APPLE_SANDBOX_TESTS=1` with `APPLE_SANDBOX_PURCHASE_ID`, `APPLE_SANDBOX_REPEAT_ID` and, optionally,
  `APPLE_SANDBOX_REFUNDED_ID` taken from those device purchases, running
  `src/billing/apple/apple-sandbox.integration.spec.ts` (6 tests). It checks real signatures, history and refunds.

## 3. Email delivery: what remains

The code (email verification at sign-up) is on backend `apple-iap` and **not deployed anywhere** yet. Remaining:

1. **You:** rotate the Brevo SMTP key, revoke the old one, and verify the sender domain in Brevo (SPF and DKIM
   passing).
2. **You, on the server:** put the key and login in the secret files (`SMTP_PASSWORD_FILE`, `SMTP_USERNAME_FILE`),
   without echoing them, and set `EMAIL_CHANNEL=smtp`, `SMTP_HOST`, `SMTP_PORT`, `EMAIL_FROM_VERIFICATION`.
3. **Deploy the branch to staging**. The live tests need the new sign-up code; production stays as it is.
4. Run the platform delivery proof to a mailbox you control.
5. Live tests on staging, with a real mailbox and a throwaway business, deleted afterwards:
   - delivery within a minute;
   - the right code signs in, with audit `{channel: "email"}`;
   - a code older than 10 minutes is refused;
   - a resend replaces the old code;
   - the 6th send in an hour is refused, and the 7th wrong attempt is refused.

Steps 3–5 need your go-ahead for a staging deployment.

## 4. Decisions to settle (D2, D3, D5)

### D2 — Apple prices

| Choice | Electronics 1 m | What Dukan keeps (15%) | Note |
|---|---|---|---|
| **A. Same as the website** | $14.99 (≈ 598 MRU) | ≈ 508 MRU (85% of 600) | the same price everywhere; Apple's share comes out of the margin |
| **B. Covers the commission** | $17.99 (≈ 718 MRU) | ≈ 610 MRU (≈ the website price) | iPhone owners pay about 20% more |

Full table for A: docs/126 §1.1. At 30% (not in the Small Business Program), A keeps about 420 MRU.

### D3 — Seat duration (one seat per purchase, as decided)

The store runs until **15 March**. On **10 January** the Owner buys "Extra seat · 1 month".

| Choice | The seat runs | On 10 February | Price |
|---|---|---|---|
| **A. Its own months** (recommended) | 10 Jan → 10 Feb | the seat ends while the store runs on; if over the limit, the Owner picks who moves (nobody is deleted) | fixed, as Apple requires |
| **B. With the store's term** | 10 Jan → 15 Mar | — | the buyer gets 2 months and 5 days for a 1-month price, unless the price varies, which Apple cannot do |

### D5 — Refund of an Apple purchase followed by later payments

The store runs until **1 February**.
- On **5 Jan**, Apple: +3 months, so it runs to 1 May.
- On **20 Jan**, Bankily: +1 month, so it runs to 1 June.
- On **25 Jan**, Apple refunds the 5 Jan purchase.

| Choice | Result | For the Owner |
|---|---|---|
| **A. Remove only the refunded months, and pull later ones earlier** (recommended) | the Bankily month runs 1 Feb → 1 Mar | keeps exactly what was paid for, with no gap |
| **B. Leave later months where they are** | locked 1 Feb → 1 May, then open 1 May → 1 Jun | a 3-month lockout despite a valid Bankily payment |

Either way, if Apple **reverses** the refund, the 3 months come back at the store's current end. Website refunds
(Bankily/Sedad) keep their manual process. Until D5 is decided, a refund is recorded but access does not change.

### D6 — Review business

Proposed in docs/126 §1.4. It needs `enforce` on production to show the expired state (see §5).

## 5. Pending

- **Per-store enforcement comparison (docs/125, docs/126 §3):** waits for a production backup restored to an
  isolated copy. SSH only after verifying the host fingerprint in the hosting console. Production stays `shadow`.
- **Follow-up: robust test contacts.** The MySQL specs build owner phones as `+222N` plus the last 7 digits of the
  clock, and 15 specs share `+2224`. Step 11 runs one file at a time, which fixed the collision seen in CI (`3b430b0`). The
  robust fix is a shared helper that makes unique contacts (a random or UUID-derived number per call, retried on
  `owner_identity_taken`), used by every MySQL spec. Then the gate's steps can run in parallel again.
