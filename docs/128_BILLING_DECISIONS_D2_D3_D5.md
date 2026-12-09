# 128 — Billing decisions D2, D3, D5: what is settled, what is built, what waits for approval (2026-12-09)

**Status:** D2 and D3 are settled. D3 is built on the `apple-iap` branches, with seats **not on sale** until §2.3 is
approved. D5 is settled as a policy, but **nothing is built** for it: the dated examples (§3.2) and the reversal
proposal (§3.3) come first, for approval.
Nothing is deployed or submitted. Production accounts are unchanged, and production `BRANCH_ENTITLEMENTS` stays `shadow`.

Throughout:
- dates are in 2027, UTC, as the server stores them;
- a term `[start → end)` includes its start and ends at its end instant;
- "locked" means past the store's paid end: data is kept, nothing is deleted.

## 1. D2 — Apple prices (settled: the nearest website-equivalent prices)

**Decision (2026-12-09).** Start with the Apple price point nearest each website price. The app shows Apple's
**localized** price only.

**Built and checked.**
- Plans shows `displayPrice` from StoreKit for every store and seat product (`app/plans.tsx`). No price is written in
  the app or on the server.
- The server grants by product ID, never by amount (`apple-products.ts`).

**Not yet seen: the actual Mauritania storefront prices.** These exist only in App Store Connect, once the products
are created:
1. Open App Store Connect → the product → Price Schedule → *View all prices*.
2. Read the **Mauritania (MRT)** row.

I have no access to App Store Connect, so the column below is the **intended base price**, not a confirmed storefront
price. Before any product is configured, you will get this table again with the storefront column read from App Store
Connect.

| Product | Website (MRU) | Intended Apple price (USD) | Mauritania storefront price | Est. proceeds at 15% | Est. proceeds at 30% |
|---|---|---|---|---|---|
| Electronics 1 m | 600 | 14.99 | *to read in ASC* | ≈ $12.74 ≈ 508 MRU | ≈ $10.49 ≈ 419 MRU |
| Electronics 3 m | 1 500 | 37.99 | *to read* | ≈ $32.29 ≈ 1 288 MRU | ≈ $26.59 ≈ 1 061 MRU |
| Electronics 12 m | 5 000 | 124.99 | *to read* | ≈ $106.24 ≈ 4 239 MRU | ≈ $87.49 ≈ 3 491 MRU |
| Money agent 1 m | 300 | 7.49 | *to read* | ≈ $6.37 ≈ 254 MRU | ≈ $5.24 ≈ 209 MRU |
| Money agent 3 m | 900 | 22.99 | *to read* | ≈ $19.54 ≈ 780 MRU | ≈ $16.09 ≈ 642 MRU |
| Money agent 12 m | 3 600 | 89.99 | *to read* | ≈ $76.49 ≈ 3 052 MRU | ≈ $62.99 ≈ 2 513 MRU |
| Both 1 m | 800 | 19.99 | *to read* | ≈ $16.99 ≈ 678 MRU | ≈ $13.99 ≈ 558 MRU |
| Both 3 m | 2 400 | 59.99 | *to read* | ≈ $50.99 ≈ 2 035 MRU | ≈ $41.99 ≈ 1 675 MRU |
| Both 12 m | 9 600 | 239.99 | *to read* | ≈ $203.99 ≈ 8 139 MRU | ≈ $167.99 ≈ 6 703 MRU |
| Extra seat 1 m | 100 | 2.49 | *to read* | ≈ $2.12 ≈ 84 MRU | ≈ $1.74 ≈ 69 MRU |
| Extra seat 3 m | 300 | 7.49 | *to read* | ≈ $6.37 ≈ 254 MRU | ≈ $5.24 ≈ 209 MRU |
| Extra seat 12 m | 1 200 | 29.99 | *to read* | ≈ $25.49 ≈ 1 017 MRU | ≈ $20.99 ≈ 838 MRU |

**Assumptions behind the estimates (all unconfirmed):**
- **[COMMISSION]**
  - The 15% column assumes the Small Business Program application is accepted. It has not been filed yet.
  - The 30% column is the standard rate.
- **[TAX]** No tax is deducted. If Apple collects tax in the buyer's storefront, proceeds are calculated on the price
  net of that tax. Mauritania's treatment has to be read in App Store Connect (Agreements, Tax and Banking) and in the
  first financial report.
- **[STOREFRONT]** Each figure assumes the Mauritania storefront shows the US-dollar base price unchanged. Apple can
  set local prices per storefront from the base price.
- **[CONVERSION]** USD to MRU at 39.9, a December 2026 rate, used for comparison only. Apple pays in your bank
  account's currency, at its own rate, on the payment date.
- **[ROUNDING]** Apple rounds its proceeds per price point. These figures are price × (1 − rate), unrounded.

## 2. D3 — Extra seats (settled; built; not on sale yet)

### 2.1 The rule

- One seat per purchase, for 1, 3 or 12 months. Its term starts when it is granted and runs for its months, as
  calendar months.
- A duration is offered **only when the store's remaining paid coverage contains the whole term**
  (`seat end ≤ paid_until`).
  - A trial, a grant (complimentary) or Sandbox access is not paid coverage.
  - The end may fall exactly on `paid_until`.
- When a duration does not fit, Plans says to renew the store first. If none fits, it shows a single notice.
- Before Apple's sheet, the seat's exact start and end are shown, and the confirmation repeats them.
- A seat holds a place at its store only inside its term. When it ends, the store may be over its limit: the Owner
  picks who keeps access, and nobody is deleted (the existing over-limit flow).
- An Apple seat is never charged again by the business period (`granted`, `monthly_amount 0`). Website seats are
  unchanged: undated, and billed with the period.

### 2.2 Built (commits on `apple-iap`)

**Backend:**

| Commit | What it adds |
|---|---|
| `106a98a` | Migration 0141: `seat_allocations.starts_at`, `ends_at`, and a unique `apple_transaction_id`. The seat census counts a dated seat only while `starts_at ≤ now < ends_at`. |
| `98129df` | `apple-seat-terms.ts`: one function decides eligibility for both the screen and the server. |
| `683ac00` | `GET /api/v1/billing/apple/seat-offers?branchId=` (each duration's dates and eligibility); details below. |

The `683ac00` purchase rules:
- A seat intent is refused with `store_renewal_required` when its term doesn't fit, and with `product_target_mismatch`
  for a seat product on a store target or the reverse.
- A delivery grants **one** dated seat per Apple transaction, however many times it arrives.
- Selling waits for `APPLE_SEATS_ENABLED=1`. Without it, seat intents answer `seats_not_available`.

**Mobile:**
- `8259a89`: the seat product IDs, the seat-offers client, and `seat-lines.ts` (with tests).
- `3dd0d0b`: the Plans section, with EN/FR/AR wording.

**Tests that genuinely ran:**
- Unit: 6 for the term rule, 5 for the seat service and 4 mobile `node --test`.
- Real MySQL, in CI step 11 (87 tests, 5 of them new):
  - offers and the server's refusal;
  - no seat on trial;
  - granted once, and counted only inside its term;
  - coverage shrank before delivery;
  - product and target mismatch.

### 2.3 Delayed Apple purchases: proposal for approval (NOT built beyond the safe hold)

**The case.** The seat was offered and the sheet opened. Apple delivered the charge later (an Ask to Buy approval, a
pending payment, a killed app), and meanwhile the store's paid coverage shrank, for example after a refund. The term no
longer fits.

**Today's safe hold (built).**
- The transaction is recorded as `rejected` with `seat_coverage_changed`, and nothing is granted.
- It is looked at again on every later delivery: restore, Apple's notification, or support.
- Once the store is renewed, the next delivery grants it, from that moment. This is tested on MySQL.
- The customer is never charged twice. But until a later delivery arrives, they are charged without a seat, which is
  why selling waits for an approved recovery.

**Example.**
- **10 Feb:** the store is paid to 15 Mar. The Owner taps "Seat · 1 month" (shown 10 Feb → 10 Mar), and Ask to Buy
  holds the charge.
- **12 Feb:** a refund moves the store's paid end back to 1 Mar.
- **14 Feb:** Apple approves and charges. The term would be 14 Feb → 14 Mar, which does not fit before 1 Mar.

| Option | What happens on 14 Feb | Seat dates | Owner's experience |
|---|---|---|---|
| **R1. Hold, tell the Owner, activate on renewal** (recommended) | Held. Plans shows "Seat paid, waiting: renew this store to start it", and the store's notice says the same. Renewing re-checks every held seat of that store in the same transaction. | If renewed on 20 Feb to 20 Mar: **20 Feb → 20 Mar** (the full month, from activation) | Pays once, gets the full term. If they do not renew within 30 days, Plans explains how to ask Apple for a refund (Apple decides refunds; we cannot issue one). |
| R2. Grant anyway, past the store's end | Seat 14 Feb → 14 Mar | runs past 1 Mar, while the store is locked 1 → 14 Mar | Simple, but breaks the D3 rule, and the days after 1 Mar are unusable. |
| R3. Grant only what fits | Seat 14 Feb → 1 Mar | 15 days for a 1-month price | Short-changed. Not recommended. |
| R4. Support only (today) | Held, no notice | when support or a later delivery acts | Charged and uninformed. Not acceptable for sale. |

R1 needs, still to build after approval:
1. A list of held seat transactions per store.
2. A re-check inside every store renewal (Apple, Bankily, Sedad), granting from the renewal instant.
3. The Plans and notice wording in EN/FR/AR.
4. The 30-day refund guidance.
5. Unit and MySQL tests.

Seats go on sale (`APPLE_SEATS_ENABLED=1`) only after R1 or another approved option is built.

## 3. D5 — Refunds of an Apple term (policy settled; examples and reversal for approval; NOT built)

### 3.1 The settled policy

1. A refunded Apple term stops granting time. Access it already gave is not clawed back, but its remaining days are
   removed.
2. **Every other term keeps its agreed dates.** Nothing is moved automatically.
3. When the refund leaves a gap before a later paid term, the Owner is **offered** an explicit option to start that
   term earlier.
   - The screen shows the revised dates.
   - It changes nothing until the Owner confirms.
4. **Moving a term.**
   - It starts at the later of *now* and *the end of the coverage just before it*.
   - It keeps its full duration: the same number of calendar months from its new start.
   - Only the **earliest** later term can move into a gap. Moving it may open a new gap, and the next term is then
     offered the same way. So terms never jump over one another.
5. **Each transaction is granted once.**
   - A move changes an existing term's dates, with the old and new dates recorded in its history. It never creates a
     second grant.

### 3.2 Dated examples

**Starting point for A–D, unless stated otherwise:**

| Term | Paid on | Dates as agreed |
|---|---|---|
| Earlier coverage (any payment) | — | … → **1 Feb** |
| **T_A** Apple, Electronics 3 months | 5 Jan | **1 Feb → 1 May** (89 days) |
| **T_B** Bankily, Electronics 1 month | 20 Jan | **1 May → 1 Jun** |

**A. Refund before the Apple term starts (25 Jan).**
- The store is open until **1 Feb**, and T_B stays **1 May → 1 Jun**. Without a move, the store is locked
  1 Feb → 1 May.
- On 25 Jan Plans offers: "Start the Bankily month (T_B) on **1 Feb**? It would run **1 Feb → 1 Mar** instead of
  1 May → 1 Jun." It changes nothing until the Owner confirms.

| Owner's choice | T_B | Locked |
|---|---|---|
| Keeps the dates | 1 May → 1 Jun | 1 Feb → 1 May, and from 1 Jun |
| Confirms on 25 Jan | **1 Feb → 1 Mar** | from 1 Mar |
| Confirms on 10 Feb (already locked) | **10 Feb → 10 Mar** (it starts at *now*) | 1 Feb → 10 Feb, and from 10 Mar |

**B. Refund during the Apple term (25 Feb).** T_A was in use from 1 Feb.
- Access through T_A ends **25 Feb**: 24 days used, 65 removed.
- The offer: T_B **25 Feb → 25 Mar** instead of 1 May → 1 Jun.
- If declined: locked 25 Feb → 1 May, then open 1 May → 1 Jun.

**C. Moving a later Apple or Sedad term.** As A, but T_B is replaced by **T_C**, Apple, 1 month, bought 20 Jan, dated
**1 May → 1 Jun**. The offer and the dates are identical to A.
- Moving T_C changes its dates only. Its transaction ID and its single grant stay as they are.
- A Sedad term (website) is handled the same way. Its proof and receipt keep their original reference, and the
  move is recorded beside them.

**D. Several later payments.** Earlier coverage to 1 Feb, then:

| Term | Dates as agreed |
|---|---|
| T_A Apple 3 m | 1 Feb → 1 May |
| T_B Bankily 1 m | 1 May → 1 Jun |
| T_S Sedad 3 m | 1 Jun → 1 Sep |
| T_C Apple 1 m | 1 Sep → 1 Oct |

Apple refunds T_A on 25 Jan. Plans offers T_B first. Each later term is offered only after the one before it has moved.

| Owner confirms | T_B | T_S | T_C | Locked |
|---|---|---|---|---|
| nothing | 1 May → 1 Jun | 1 Jun → 1 Sep | 1 Sep → 1 Oct | 1 Feb → 1 May, from 1 Oct |
| T_B only | **1 Feb → 1 Mar** | 1 Jun → 1 Sep | 1 Sep → 1 Oct | **1 Mar → 1 Jun**, from 1 Oct |
| T_B and T_S | 1 Feb → 1 Mar | **1 Mar → 1 Jun** | 1 Sep → 1 Oct | **1 Jun → 1 Sep**, from 1 Oct |
| all three (one screen listing every revised date) | 1 Feb → 1 Mar | 1 Mar → 1 Jun | **1 Jun → 1 Jul** | from 1 Jul |

Each term keeps its months: 1, 3 and 1. Calendar months differ in days: T_B was 31 days in May and is 28 in February.

### 3.3 Apple reversing the refund: proposal for approval

**Rule proposed: the reinstated term fills free time only.**
- When Apple reverses a refund, the term is owed the days that the refund removed:
  - all of it, if refunded before it started;
  - the unused rest, if refunded during it.
- Those days are placed **from the reversal instant**, in the free time between existing terms. They skip over every
  other term, which keeps its dates (agreed, or moved by the Owner).
- This avoids overlapping time, because a day is never covered by two terms.
- It avoids duplicated time, because the days owed are exactly the days removed. A second reversal notification finds
  the term already reinstated and does nothing.
- In days, because the reinstated time may be split around other terms.

**E. Reversal before any move.** As A, refunded 25 Jan, no move. Apple reverses on **10 Feb**. 89 days are owed.
- Free time from 10 Feb: **10 Feb → 1 May**, 80 days. T_B keeps 1 May → 1 Jun. The remaining 9 days follow it:
  **1 Jun → 10 Jun**.
- The store is open 10 Feb → 10 Jun with no overlap. It was locked 1 → 10 Feb while the refund stood.

**F. Reversal after the move.** As A, and the Owner moved T_B to **1 Feb → 1 Mar** on 25 Jan. Apple reverses on
10 Feb. 89 days are owed.
- The first free time is 1 Mar, so T_A gets **1 Mar → 29 May**. T_B stays 1 Feb → 1 Mar, as the Owner confirmed.
- Nothing moves back automatically.

**G. Reversal of a refund made during the term.** As B, refunded 25 Feb, with 65 days unused. Apple reverses on
**10 Mar**.

| Case | T_B | Reinstated T_A |
|---|---|---|
| No move | 1 May → 1 Jun | **10 Mar → 1 May** (52 days) + **1 Jun → 14 Jun** (13 days) |
| T_B moved to 25 Feb → 25 Mar | 25 Feb → 25 Mar | **25 Mar → 29 May** (65 days) |

**H. Several later terms, all moved (D, last row), then a reversal on 10 Feb.** 89 days are owed, and the first free
time is 1 Jul, so T_A gets **1 Jul → 28 Sep**.

**What reversal needs that the schema lacks.** A reinstated term may be split into two pieces (E, G).
`branch_periods.apple_transaction_id` is unique today, so that needs one of:
- a small segments table, one transaction to many date ranges (recommended);
- or the unique key changed to *(transaction, segment number)*.

Either way, the grant-once checks stay keyed on the transaction.

**Alternatives you may prefer:**
- **Never split:** place the whole term after the last term. In E: **1 Jun → 29 Aug**, leaving 10 Feb → 1 May locked.
- **Ask the Owner on reversal too.**

To build after approval:
1. The refund removal itself (today a refund is recorded, but access does not change).
2. The gap offer and confirmation screen, with revised dates and EN/FR/AR.
3. The move history.
4. Reinstatement on reversal.
5. Unit and MySQL tests for every example above.

## 4. Portal and other wording

- The **website portal** sells website seats, which are undated and billed with the business period. Its rules don't
  change, so its wording doesn't either.
- One visible effect: an expired Apple seat stops counting toward the store's seat limit, through the shared seat
  census.
- The portal front end (`erp-control-web/`, untracked) is left untouched, as asked.
- The app's seat wording is the new `plans.seats.*` keys (EN/FR/AR).
- App Store product descriptions should say: "One extra staff seat at one store, for N month(s), within the store's
  paid access. Does not renew."

## 5. What genuinely ran, and what remains untested

| Ran | Where |
|---|---|
| Seat term rule, seat service, mobile seat lines | local unit tests and CI |
| Seat purchase, refusal, single grant, census by date, delivery after coverage shrank | **real MySQL** in CI step 11 (87 tests in all) |
| Migration 0141 from empty, strict `sql_mode` | CI step 2 |
| Mobile type-check, lint, Jest (578), `node --test` files | local, then mobile CI |
| Staging preflight SMTP/Apple checks | local run with sample names (failures printed as expected) |

| Not tested | Why |
|---|---|
| Any real StoreKit purchase, including seats | needs the Apple setup in §6 and a TestFlight build |
| The Plans seat section on a device | the IAP screen is iOS-only; it has not been rendered against a live server with seats enabled |
| R1 recovery, D5 refunds, moves, reversal | not built: waiting for approval |
| Staging email delivery | needs your rotated key and a staging deploy go-ahead |
| Mauritania storefront prices and proceeds | read only in App Store Connect |

## 6. Credentials and account setup still needed (no secret values here)

**Apple: for genuine iPhone sandbox purchases**

| # | Who | What | Where it goes |
|---|---|---|---|
| 1 | You | Paid Applications Agreement, tax forms, banking | App Store Connect → Business |
| 2 | You (optional) | Small Business Program application (the 15% rate) | developer.apple.com |
| 3 | You | 12 non-renewing products, with the exact IDs in docs/127 §2, the prices from §1, and EN/FR/AR names. Seats stay out of review until §2.3 is built. | App Store Connect → In-App Purchases |
| 4 | You | Read and send the Mauritania storefront prices (§1) **before** saving any price | — |
| 5 | You | App Apple ID (numeric) | `APPLE_APP_APPLE_ID` in the staging `api.env` |
| 6 | You | In-App Purchase key: Issuer ID, Key ID, `.p8` downloaded once | IDs in `api.env`. The `.p8` goes in `${STAGING_SECRETS_DIR}/apple/`, mounted read-only (`0b5d31a`), with `APPLE_IAP_KEY_PATH=/run/secrets/apple/<file>.p8`. Never in chat or a commit. |
| 7 | You | Apple Root CA G3 (public certificate) | `${STAGING_SECRETS_DIR}/apple/roots/`, with `APPLE_ROOT_CA_DIR=/run/secrets/apple/roots` |
| 8 | You | Notifications V2 URL, set for Sandbox: `https://<staging API host>/api/v1/billing/apple/notifications` | App Store Connect → App Information |
| 9 | You | Sandbox Apple Accounts, at least one set to the Mauritania storefront | Users and Access → Sandbox |
| 10 | You | EAS/TestFlight build of mobile `apple-iap`, pointed at staging | your Expo account (EAS credentials) |
| 11 | Server | `APPLE_ENVIRONMENT=Sandbox`, `APPLE_BUNDLE_ID=mr.tsxmr.dukanerp`, and no `APPLE_ACCEPT_SANDBOX`. The preflight (`45b4cd6`) enforces all of these. `APPLE_SEATS_ENABLED` stays unset until §2.3. | staging `api.env` |

**Email: for staging verification**

| # | Who | What |
|---|---|---|
| 1 | You | Rotate the Brevo SMTP key, revoke the old one, and record the date in `SMTP_KEY_ROTATED_ON` |
| 2 | You | Verify the sender domain in Brevo (SPF and DKIM passing) |
| 3 | You | Staging `api.env`: `EMAIL_CHANNEL=smtp`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` (the new key), `EMAIL_FROM_VERIFICATION`. The preflight now refuses an incomplete set (`45b4cd6`). |
| 4 | You | A mailbox you control for the delivery proof and the live tests (docs/127 §3) |
| 5 | You | Go-ahead for a staging deployment of `apple-iap`: migrations 0139–0141 and the sign-up code |
