# 127 — Release review pack (2026-12-09)

**Status:** for review. Nothing is deployed or submitted. §1 is approved and applied; §4 is still open.
Background: docs/123 (IAP design), docs/125 (per-store rollout), docs/126 (preparation and CI).

## 1. Exception: unzipper (approved 2026-12-09, applied in CI)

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

### 1.3 Source-pattern guard (`34f9dc9`)

`src/imports/unzipper-exposure.spec.ts` fails the unit job if any application module:
- imports `unzipper` (in any form);
- calls `Extract(`, `Open.file|url|s3|s3_v3|buffer|custom(`, or `.extract({ path: … })`;
- uses exceljs's streaming reader (`exceljs/lib/stream`, `stream.xlsx`, `WorkbookReader`);
- opens `exceljs` anywhere but `imports/sheet-reader.ts`, or stops using `xlsx.load` there.

A self-test proves each pattern catches a sample.

**What this proves and what it does not.** This is a guard against the known ways in: it matches source patterns. It
is **not** proof that arbitrary code cannot reach `Extract` or `Open.*().extract`. It would miss a dynamic `require`
built from a string, an alias, or a new dependency that calls unzipper itself. The evidence for the exception is the
review in §1.2. The guard stops the known regressions, and the 2027-03-09 review repeats §1.2 against the tree as it
is then.

### 1.4 Gate (`7714223`, workflow `3112846`)

The workflow step `npm audit --omit=dev --audit-level=high` is replaced by two steps: the gate's own tests
(`node --test scripts/audit-gate.test.js`) and the gate itself (`node scripts/audit-gate.js`). The gate reads
`npm audit --omit=dev --json`, the lockfile, and the reviewed file `audit-exceptions.json`:

```json
[
  {
    "advisory": "GHSA-2756-j7rr-9464",
    "package": "unzipper",
    "version": "0.10.14",
    "allowDerived": [{ "package": "exceljs", "version": "4.4.0" }],
    "evidence": "docs/127 §1.2; source-pattern guard src/imports/unzipper-exposure.spec.ts",
    "reviewBy": "2027-03-09",
    "removeWhen": "exceljs ships a release whose unzipper is >= 0.12.4 and its streaming reader works, or exceljs is replaced"
  }
]
```

**Rules:**
- **Exact match.** A high or critical advisory passes only if an entry matches its GHSA ID, its package and the
  package's installed version, read from the lockfile. A matching ID on a different package does not count.
- **Derived findings.** `exceljs`'s derived high passes only when both of these hold:
  - the entry names `exceljs@4.4.0` in `allowDerived`;
  - every high or critical cause behind it is itself excepted.

  Any new advisory of its own, or archiver or uuid becoming high, fails the gate.
- **Expiry.** The gate fails the day after `reviewBy`.
- **Version drift.** It fails when unzipper or exceljs is installed at any other version.
- **Stale exception.** It fails when the entry no longer matches any finding.
- **Fails closed.** It fails when:
  - npm audit cannot run or exits with an unexpected code;
  - its output is not JSON, or contains an `error`;
  - the report is not `auditReportVersion` 2;
  - an entry, advisory or severity has an unrecognised shape;
  - the metadata counts disagree with the findings listed;
  - an installed version is unknown or not unique;
  - the exceptions file has a missing or unknown field.
- **Logging.** Each exception applied is printed on every run.
- **Scope.** Dev-only advisories are still outside this gate. The @nestjs/cli findings stay as recorded in docs/126 §6.2.

**Tests** (`scripts/audit-gate.test.js`, 17 pass). They check that:
- the reviewed finding passes, and the committed file passes;
- these fail:
  - an unrelated high finding;
  - an unrelated critical finding;
  - a mixed finding: the reviewed advisory plus a new one on unzipper, a new advisory of exceljs's own, or a parent
    turning high;
  - a derived finding that no entry names;
  - a derived finding at another version;
  - an expired entry (the review date itself still passes);
  - version drift;
  - a stale entry;
  - an ID on the wrong package;
  - malformed entries;
  - ten kinds of malformed or error audit output;
  - an unknown installed version;
  - npm audit that cannot run.

**Review date:** 2027-03-09.
**Removal condition:** as `removeWhen` says. The review checks for a new exceljs release and repeats §1.2.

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
   `https://<api host>/api/v1/billing/apple/notifications`.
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

**Update 2026-12-09:** D2 and D3 are settled, and D5 has a settled policy. See docs/128 for what is built, the dated
D5 examples, and the two proposals awaiting approval. The options below are kept as the record of the choice.

All dates below are in one year, at the store's local time. "Locked" means the store is past its end date. Its data is
kept and nothing is deleted.

### D2 — Apple prices (proceeds are ESTIMATES)

| Choice | Electronics 1 m | Estimated amount Dukan keeps | Note |
|---|---|---|---|
| **A. Same as the website** | $14.99 (≈ 598 MRU) | ≈ 508 MRU at 15%, ≈ 420 MRU at 30% | the same price everywhere; Apple's share comes out of the margin |
| **B. Covers the commission** | $17.99 (≈ 718 MRU) | ≈ 610 MRU at 15%, ≈ 503 MRU at 30% | iPhone owners pay about 20% more |

The proceeds figures are **estimates only**. They assume all of the following, and none is confirmed yet:
- **Storefront price:** the dollar tier is what the Mauritania storefront (or the buyer's storefront) actually shows.
  Apple sets local prices per storefront from the base price you choose.
- **Commission:** 15% assumes the Small Business Program application is accepted. Without it, the rate is 30%.
- **Taxes:** Apple deducts any tax it collects in the buyer's storefront before calculating proceeds. The estimates
  assume no deduction.
- **Conversion:** 39.9 MRU per USD, a rate from December 2026. Apple pays in the currency of your bank account, at its
  own rate, on the payment date.

These are confirmed when App Store Connect shows the price per storefront and the proceeds for each product (§2, step 6),
and when the first financial report arrives. Full table: docs/126 §1.1.

### D3 — Seat duration (one seat per purchase, as decided)

**Main case.** The store runs to **15 Mar**. On **10 Jan** the Owner buys "Extra seat · 1 month".

| Choice | The seat runs | What happens on 10 Feb |
|---|---|---|
| **A. The seat's own term** (recommended) | 10 Jan → 10 Feb | The seat ends while the store runs on. If the store is now over its user limit, the Owner picks who keeps access. Nobody is deleted. |
| **B. Same end date as the store** | 10 Jan → 15 Mar | Nothing. The buyer gets 2 months and 5 days for the price of 1. A store renewal would extend every seat again, so a seat's price no longer matches what it buys. Apple prices are fixed per product, so this cannot be priced per day. |

**When the seat's own term runs past the store's end** (only under A). On **10 Feb** the Owner buys "Extra seat ·
3 months", so the seat runs 10 Feb → **10 May**. The store still ends **15 Mar**. The Owner renews the store on **1 Apr**
for 1 month, so it then runs 1 Apr → **1 May**.

| Sub-choice | 15 Mar → 1 Apr (store locked) | 1 Apr → 1 May | 1 May → 10 May (store locked again) | Seat's last day |
|---|---|---|---|---|
| **A1. The seat keeps its dates** (recommended) | The seat cannot be used, because the store is locked. Its clock keeps running. | Seat in use | Seat unusable. If the store is renewed on 5 May, the seat works 5 → 10 May. | **10 May** |
| **A2. Seat time pauses while the store is locked** | Paused for 17 days | Seat in use | Paused again from 1 May, with 26 days left (10 Feb → 15 Mar and 1 Apr → 1 May used 63 of the seat's 89 days). | 26 days after the next renewal. If renewed on 5 May: **31 May** |
| **A3. Sell only seats that fit inside the store's term** | — | — | — | On 10 Feb the store has 1 month and 5 days left, so only "1 month" is offered (10 Feb → 10 Mar). 3 m and 12 m stay hidden until the store is renewed. |

- **A1** is simple and matches what the receipt says. The cost is that seat days pass while the store is locked.
- **A2** gives back every seat day. The cost is a moving end date that is harder to explain, plus more code and
  testing.
- **A3** avoids the overlap. The cost is that it adds a rule to the purchase screen, and the store's term itself can
  still be shortened later by a refund (D5).

Whichever is chosen, the seat's dates are shown on the Plans screen.

### D5 — Refund of an Apple purchase followed by later payments

**Main case.**

| Date | Event | Store's end afterwards |
|---|---|---|
| (start) | — | **1 Feb** |
| **5 Jan** | Apple purchase, Electronics 3 months, appended at the end: 1 Feb → 1 May | 1 May |
| **20 Jan** | Bankily payment, Electronics 1 month, appended at the end: **1 May → 1 Jun**. The app shows this end date at payment time. | 1 Jun |
| **25 Jan** | Apple refunds the 5 Jan purchase. Its period 1 Feb → 1 May has not started yet. | depends on the choice |

| Choice | Bankily month runs | Open | Locked | For the Owner |
|---|---|---|---|---|
| **A. Move later payments earlier** | **1 Feb → 1 Mar** | to 1 Mar | from 1 Mar | No gap, but the paid month ends **3 months earlier** than the 1 Jun shown at payment. An Owner who paid "for May" loses May. |
| **B. Keep each payment's original dates** | **1 May → 1 Jun** (as paid) | to 1 Feb, then 1 May → 1 Jun | 1 Feb → 1 May, and from 1 Jun | Exactly the dates shown at payment, but a 3-month gap where the store is locked. |
| **C. Keep the original dates, and let the Owner start the month now** | 1 May → 1 Jun, or, if the Owner chooses "start now" on 25 Jan, **1 Feb → 1 Mar** | as B, or as A | as B, or as A | The Owner decides. It needs one more screen (or a support action) and a record of the choice. |

**The same refund later, after some Apple time was used.** Same purchases, but Apple refunds on **25 Feb**. The store
used the Apple time from 1 Feb to 25 Feb.

| Choice | Result |
|---|---|
| **A** | The Bankily month moves to 1 Feb → 1 Mar. 24 of its days have already passed, so the store **locks on 1 Mar**. |
| **B** | The store **locks on 25 Feb** (the refund date). It opens again 1 May → 1 Jun. |
| **C** | As B. If the Owner chooses "start now" on 25 Feb, the month runs **25 Feb → 25 Mar**, a full month from the choice. |

**For every choice:**
- If Apple **reverses** the refund (for example on 10 Mar), the 3 months are added back at the store's end as it
  stands that day. Under B, that is 1 Jun → 1 Sep.
- Website refunds (Bankily/Sedad) keep their manual process.
- Until D5 is decided, a refund is recorded but access does not change.

C is the most flexible, B is the most literal and A is the simplest to explain. No choice is recommended until you
decide what an Owner is promised at payment time: a fixed set of dates, or a number of months.

### D6 — Review business

Proposed in docs/126 §1.4. It needs `enforce` on production to show the expired state (see §5).

## 5. Pending

- **Per-store enforcement comparison (docs/125, docs/126 §3):** waits for a production backup restored to an
  isolated copy. SSH only after verifying the host fingerprint in the hosting console. Production stays `shadow`.
- **Follow-up: robust test contacts.** The MySQL specs build owner phones as `+222N` plus the last 7 digits of the
  clock, and 15 specs share `+2224`. Step 11 runs one file at a time, which fixed the collision seen in CI (`3b430b0`). The
  robust fix is a shared helper that makes unique contacts (a random or UUID-derived number per call, retried on
  `owner_identity_taken`), used by every MySQL spec. Then the gate's steps can run in parallel again.
