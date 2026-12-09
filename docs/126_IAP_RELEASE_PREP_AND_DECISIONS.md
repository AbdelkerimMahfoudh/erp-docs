# 126 — Apple IAP release preparation and open decisions (2026-12-09)

Status: **preparation only.** Nothing is deployed or submitted. Production accounts, including Test-boutique, stay unchanged.
Production `BRANCH_ENTITLEMENTS` stays `shadow`. Seats stay **one per purchase** (D4).

## 1. Decision table (owner to decide)

### 1.1 Apple prices, website prices and estimated proceeds (D2 — OPEN)

Website prices are from `billing/period-offers.ts` (docs/123 §2). The Apple prices are the points docs/123 suggests at
about 39.9 MRU per US dollar, close to the website price. **Proceeds** are an estimate: 85% of the price, assuming the
Small Business Program, converted at 39.9 MRU/USD. The estimate leaves out any tax Apple withholds in the storefront and
currency movements. The storefront currency still needs confirming in App Store Connect.

| Product | Website (MRU) | Apple price | ≈ MRU | Est. proceeds (USD) | ≈ MRU kept |
|---|---|---|---|---|---|
| Electronics 1 m | 600 | $14.99 | 598 | $12.74 | 508 |
| Electronics 3 m | 1 500 | $37.99 | 1 516 | $32.29 | 1 288 |
| Electronics 12 m | 5 000 | $124.99 | 4 987 | $106.24 | 4 239 |
| Money agent 1 m | 300 | $7.49 | 299 | $6.37 | 254 |
| Money agent 3 m | 900 | $22.99 | 917 | $19.54 | 780 |
| Money agent 12 m | 3 600 | $89.99 | 3 591 | $76.49 | 3 052 |
| Both 1 m | 800 | $19.99 | 798 | $16.99 | 678 |
| Both 3 m | 2 400 | $59.99 | 2 394 | $50.99 | 2 035 |
| Both 12 m | 9 600 | $239.99 | 9 576 | $203.99 | 8 139 |
| Extra seat 1 m | 100 | $2.49 | 99 | $2.12 | 84 |
| Extra seat 3 m | 300 | $7.49 | 299 | $6.37 | 254 |
| Extra seat 12 m | 1 200 | $29.99 | 1 197 | $25.49 | 1 017 |

Options:

- **(a) Same as the website.** The table above. Dukan keeps about 85% of the website price.
- **(b) Covers the commission.** Price ÷ 0.85, rounded to the next Apple price point. For example, Electronics 1 m
  becomes about $17.99. Proceeds then roughly equal the website price.

The app never shows a website price (guideline 3.1.3), so the two prices are never seen side by side.

### 1.2 Seat duration (D3 — OPEN; D4 decided: one seat per purchase)

- **(a) A seat runs its own months from purchase** (recommended: a fixed Apple price buys a fixed length).
- **(b) A seat ends with its store's term** (would need prorating, which fixed Apple prices cannot express).

Worked example: the store is active until 15 March. On 10 January the Owner buys "Extra seat · 1 month".

- (a) The seat runs 10 January → 10 February. On 10 February the store still runs, but the seat ends. If the store
  then has more users than seats, the existing over-limit rule decides who must be reassigned. Nobody is deleted.
- (b) The seat would run to 15 March: 2 months and 5 days for the price of 1 month. Otherwise the price would have to
  vary, which Apple prices cannot do.

The server refuses seat products until D3 is decided.

### 1.3 Refunds, followed by later Apple or Bankily/Sedad payments (D5 — OPEN; not implemented)

Today a refund is **recorded** (`apple_transactions.status = refunded`, `branch_periods.refunded_at`) but **does not
change access** (docs/123 §4.3).

Worked example: the store is active until 1 February.

1. On 5 January, Apple: +3 months, so the store runs to 1 May.
2. On 20 January, Bankily (website): +1 month, so the store runs to 1 June.
3. On 25 January, Apple refunds step 1.

- **(D5a, recommended) Remove only the refunded months and pull later terms earlier.** Step 2's month then runs
  1 Feb → 1 Mar. The Bankily/Sedad payment keeps its full length and is never lost. An Apple renewal bought after the
  refund stacks after 1 March.
- **(D5b) Keep later terms where they are.** The store has a gap from 1 Feb to 1 May, then runs 1 May → 1 June. This is
  simpler to explain, but the Owner is locked out during the gap even though they paid by Bankily.
- **Refund reversal** (Apple cancels its refund): the months return at the store's current end under either option.
- **Website refunds** (Bankily/Sedad) keep their existing manual process. This plan does not change them.

### 1.4 Review business (D6 — OPEN)

The proposal is a new, ordinary business created on production by the **normal email sign-up**, with no test flag and
no bypass. It has one store per activity:

| Store | State shown | What it demonstrates |
|---|---|---|
| Electronics store | trial running (shown as "Active") | Plans screen with a date, then "Add 1 / 3 / 12 months" through Apple's sheet |
| Money agent store | trial ended (shown as "Expired"), read-only | a locked store, the purchase that reopens it, and Restore |
| Pending store request | waiting | buying the first months of a store added in the app |

Sign-in credentials are given only in App Store Connect's review notes. A Sandbox purchase gives capped Sandbox access
(0140), never paid time. The expired state needs `BRANCH_ENTITLEMENTS=enforce` on production; under `shadow` a Sandbox
purchase changes nothing (docs/125). So D6 depends on the docs/125 rollout.

## 2. Email delivery configuration (production; not done)

The rotated Brevo key must never appear in a commit, a log, a shell history or this chat.

1. In Brevo, create a new SMTP key and revoke the old one. Note only its name, not its value.
2. On the server, write the key into the secret file named by `SMTP_PASSWORD_FILE`, with mode 0600 and owned by the
   service user. Do it with an editor or `read -s`, never `echo KEY >`, so the key stays out of history. Put the
   login in `SMTP_USERNAME_FILE` the same way.
3. In the production env file, set `EMAIL_CHANNEL=smtp`, `SMTP_HOST=smtp-relay.brevo.com`, `SMTP_PORT=587`,
   `EMAIL_FROM_VERIFICATION` (on a sender domain verified in Brevo, with SPF and DKIM passing), and keep the daily
   limits (`EMAIL_DAILY_SAFETY_LIMIT`, `EMAIL_DAILY_RESERVE`, `EMAIL_RECIPIENT_DAILY_LIMIT`).
4. Restart the API. Check that its start-up log names the channel and never prints the key.
5. Run the delivery proof (`MessagingDeliveryProof`, platform console) to a mailbox you control.
6. Live tests, using a real mailbox and a throwaway business, deleted afterwards:
   - **delivery:** email sign-up; the code arrives within a minute;
   - **verification:** the right code signs the Owner in, and the audit shows `registration.verification_sent` and
     `registration.verified` with `{channel: "email"}` only;
   - **expiry:** a code older than 10 minutes is refused;
   - **resend:** a resend sends a new code and the old one stops working; the 6th send within an hour is refused; the
     7th wrong attempt is refused.

Steps 5 and 6 can only run after steps 1–4. They have not been run.

## 3. Read-only production access comparison (prepared; not run)

The script is `backend/scripts/branch-entitlement-compare.ts`. It refuses to run unless `ENTITLEMENT_COMPARE_ON_COPY=1`,
and refuses `NODE_ENV=production`. **It is run against a copy, never the live database:**

1. Take a fresh copy of the nightly production backup (restore it into a separate, isolated MySQL instance), or use a
   read-only replica user that has `SELECT` only.
2. `ENTITLEMENT_COMPARE_ON_COPY=1 APP_DATABASE_URL=<copy> npx ts-node scripts/branch-entitlement-compare.ts > compare.json`
3. Report: the count of stores whose decision changes; each change **from open to closed** (these block `enforce`);
   and each store whose state is `locked`/`suspended`.
4. Destroy the copy. No account is written to.

SSH access: verify the host fingerprint through the hosting console first (§7); host-key checking is never disabled.
`enforce` is proposed only after the report shows no unexplained
open-to-closed change (docs/125 steps 1–6).

## 4. Genuine Apple sandbox test checklist

**App Store Connect setup still needed:**

1. Sign the Paid Applications agreement, and complete tax and banking. Products cannot be tested until this is done.
2. Enrol in the Small Business Program, if eligible (the 15% rate assumed in §1.1).
3. Create **12 non-renewing subscription products**. Their IDs must match `src/billing/apple-products.ts`. Each needs
   a price (D2), a display name and description in EN/FR/AR, and a review screenshot. The 3 seat products stay
   unsubmitted until D3 is decided.
4. Add the products to the app version. Set the App Store Server Notifications **V2** URL (production and sandbox)
   to `POST /v1/billing/apple/notifications`.
5. Create an In-App Purchase API key (issuer ID, key ID, `.p8`) for the server's history lookup. Store it as a secret
   file, never in env text or a commit.
6. Create Sandbox Apple accounts, and confirm the Mauritania storefront and its currency.

**Device test (TestFlight build, Sandbox account):**

- [ ] Plans lists each store with its state and date before any button; prices come from StoreKit.
- [ ] Buy "Electronics · 1 month": the confirmation names where the months go, the sheet completes, and the server
      records the transaction before `finishTransaction`.
- [ ] Kill the app mid-purchase, relaunch: the unfinished transaction is delivered once and finished.
- [ ] Airplane mode after paying: the transaction is kept, then delivered when back online.
- [ ] Restore on a second device signed in to the same Dukan account.
- [ ] A Sandbox purchase on production gives capped Sandbox access, not paid time (needs `enforce`).
- [ ] A refund from the Sandbox account arrives as a notification and is recorded. Access is unchanged until D5.
- [ ] EN/FR/AR wording; the Arabic store name shows on Plans.
- [ ] No link, website price or other way to pay is visible anywhere on iOS.

## 5. CI fixes (2026-12-09)

- backend `216d433`: `AppleNotification` (platform realm) and `AppleTransaction` (nullable company until matched) are now
  listed in `tenant-models.spec.ts`.
- backend `9e48406`: `.gitleaksignore` entry for the made-up UUID at `apple-purchase.spec.ts:30` (commit `acadc72`).
- mobile `dd04f61`: `storeKit()` lives in `lib/apple-iap/native-kit.ts`; the web build gets `native-kit.web.ts`, so
  expo-iap is not in the web bundle.
- mobile `78b781c`: a narrow bundle-audit exception for expo-iap **6.7.2**. These are the exact strings, each
  allowed only in the module named and only on native builds:

  | Module (`node_modules/expo-iap/build/…`) | String | What it is |
  |---|---|---|
  | `modules/ios.js` | `Linking.openURL('https://apps.apple.com/account/subscriptions')` | `deepLinkToSubscriptionsIOS`, never called by the app |
  | `modules/android.js` | `https://play.google.com/store/account/subscriptions?package=` | `deepLinkToSubscriptionsAndroid`, never called |
  | `modules/android.js` | `Linking.openURL(c)` | the same function's call |
  | `index.js` | `https://openiap.dev/docs/apis/request-purchase` | a developer error message |
  | `utils/firstPurchaseNotice.js` | `https://openiap.dev/showcase` | a developer console notice |
  | `kit-api.js` | `https://kit.openiap.dev` | the library's optional hosted-API base URL, unused by the app |

  Tests in `lib/audit-bundle.test.ts` show these still fail:
  - an external-payment link in app code;
  - the same Apple link written by app code;
  - that string from another expo-iap module or another package;
  - a new address or call inside a reviewed module;
  - any of these on the web.

  An exception that no longer matches, or another installed version, is itself a finding.
- mobile `651ad63`: Plans shows the store's Arabic name when present (`displayName`), with the Latin name as fallback.

## 6. Dependency advisories (high and critical; same on the base branch; not fixed yet)

"Runtime" means installed as a production dependency. For the mobile app, a separate CI step checks only the modules
that actually end up in the shipped bundles (`audit-shipped-deps.js`), and it passed.

| Repo | Package (installed) | Severity | Path | Reached by Dukan? | Fix |
|---|---|---|---|---|---|
| backend | ws 8.22.2 | high (DoS via pongs) | runtime, via puppeteer-core | client to our own headless Chrome only | **in-range → 8.23.x (necessary)** |
| backend | unzipper 0.10.14 | high (zip slip) | runtime, via exceljs | no: `sheet-reader.ts` uses `xlsx.load` (jszip); unzipper is only in exceljs's streaming reader | override to 0.12.5, or keep with a documented exception |
| backend | glob 7.2.3 / 10.4.5 | high (glob **CLI** `-c`) | runtime via archiver-utils; build via @nestjs/cli | no: the library API is not affected | none needed at runtime; comes with the @nestjs/cli 12 upgrade |
| backend | exceljs 4.4.0 | high (by its dependencies) | runtime | as above | npm suggests 1.7.0, a **downgrade**; do not apply |
| backend | cross-spawn | critical (Windows batch-file injection) | build/dev | build tooling only | in-range |
| backend | @nestjs/cli 10, picomatch, tmp | high | build/dev | no | @nestjs/cli 12 (major), an **unrelated upgrade** |
| mobile | zod 4.4.3 | high (memory, oversized collections) | production tree, but not shipped (CI: build and test tooling only) | no | in-range → 4.6.7 |
| mobile | ws 7.5.13 / 8.22.1 | high | Metro/CLI dev server | no (not in the bundle) | in-range |
| mobile | cross-spawn | critical | Expo CLI (build); fails `audit-shipped-deps.js`, which refuses any critical advisory, shipped or not | no (not in the bundle) | **in-range (necessary: it is the remaining mobile CI failure)** |

**Necessary:** in-range bumps of cross-spawn (both repos) and backend ws; mobile ws and zod are low-risk, in-range, and good to include. Then either override unzipper to 0.12.5 or record a reviewed
exception for it, because the backend gate (`--audit-level=high`, runtime) still fails on unzipper and glob without a
major change.
**Unrelated upgrades** (separate work): @nestjs/cli 12 and anything npm marks `isSemVerMajor`.

## 7. SSH access for §3

The earlier read-only SSH check stopped at host-key verification. Before connecting:
1. Read the server's host-key fingerprint from the hosting provider's console (the server's console, or the
   provider's SSH key page).
2. Compare it with the fingerprint SSH shows (`ssh-keygen -lf` on the offered key).
3. Accept it only if they match. Host-key checking is never disabled (`StrictHostKeyChecking=no` is not used).
