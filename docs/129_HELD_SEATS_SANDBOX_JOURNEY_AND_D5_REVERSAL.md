# 129 — Held seat purchases (R1), the Sandbox test journey, and D5 reversal options (2026-12-10)

> **Corrections (2026-12-10, see docs/130):** one console administrator is enough to open, confirm or refuse a proof
> (S5 uses one account); Apple's refund sheet cannot be pointed at a given held transaction (§1.1 item 5 now says so
> before it opens); D5 Option 1 is built (docs/130), so §3 is history.

**Status:** R1 is built on the `apple-iap` branches. Seats are still **not on sale** (`APPLE_SEATS_ENABLED` is unset
everywhere). D5 is **not built**: §3 sets out its two reversal options for a choice.
Nothing is deployed or submitted, and production accounts are unchanged.

Notation:
- Dates are UTC.
- `[a → b)` covers a up to the instant b.
- Durations are whole days unless they are calendar months.

## 1. R1 — held seat purchases (approved 2026-12-10; built)

### 1.1 The rules

1. **When a seat is held.** Apple charged a seat whose term the store's coverage no longer contains when the charge
   arrives. It is recorded as **held**: `apple_transactions.status = rejected`, `reject_reason = seat_coverage_changed`.
2. **Reconsidered on every coverage change, without Apple.** Every write of a store's `paid_until` or `sandbox_until`
   calls `reconsiderHeldSeatsTx` in the same database transaction. That covers:
   - an Apple store purchase;
   - an approved website payment (Bankily or Sedad, `applyPaidTx`);
   - a console decision on the business timeline (`inheritCompanyTimelineTx`, `followCompanyTimelineTx`);
   - Sandbox access.

   A later delivery by Apple still works too, but nothing waits for one.
3. **Granted once, in full.**
   - The full purchased months, starting at the moment the coverage allows it: `addMonths(now, months) ≤ coverage end`.
   - The purchase row is locked and read again before granting, and `seat_allocations.apple_transaction_id` is unique.
     A second renewal, a redelivery or a race grants nothing more.
   - Held seats of one store are considered oldest first.
4. **Shown at once.** `GET /api/v1/billing/apple/seat-offers` returns `held[]` for each held seat:
   - the months;
   - the purchase date;
   - why it hasn't started;
   - `requiredPaidUntil`, the paid end that would start it now;
   - `wouldRun`, the dates it would then have;
   - `refundAvailable`, which is true from the first moment;
   - `refundReminder`, which turns true after 30 days held.

   Plans shows held seats whether or not seats are on sale.
5. **Refund guidance at once.** Plans has an "Ask Apple for a refund" button from the start. It opens Apple's own
   refund request sheet (StoreKit `beginRefundRequest`, via expo-iap `beginRefundRequestIOS`).
   - If the sheet can't open, the message gives the iPhone Settings path. No website address, as the app's access
     boundary requires.
   - Limitation (verified 2026-12-10 in the OpenIAP Apple source used by expo-iap): `beginRefundRequestIOS(sku)`
     takes the product's **latest** transaction (`Product.latestTransaction`), and no call accepts a transaction ID.
     StoreKit itself has `Transaction.beginRefundRequest(for: transactionID, in:)`, but expo-iap does not expose it.
     So Plans says, **before** the button, that Apple's form opens for the most recent purchase of that seat product
     and that the Owner should check the date Apple shows; it never implies the held purchase is selected.
6. **Refund while held.**
   - Apple's REFUND notification makes the row `refunded`, which is final: no renewal or redelivery activates it.
   - If Apple **reverses** that refund, the row goes back to **held**, never to `granted` without a seat. It is
     reconsidered immediately, and granted if the store now covers it.
7. **Sandbox follows the same rule, kept apart from paid time.**
   - **Staging** (`APPLE_ENVIRONMENT=Sandbox`): Sandbox purchases are the real thing under test. They grant paid time,
     and seats live inside `paid_until`, exactly as in production.
   - **Production server with `APPLE_ACCEPT_SANDBOX=1`** (App Review): a Sandbox store purchase grants only
     `sandbox_until` (capped at 14 days). A Sandbox seat must fit inside `sandbox_until` and is capped the same way. It
     is marked `seat_allocations.sandbox = 1` (migration 0142) and never touches `paid_until`.
   - A real purchase never uses Sandbox coverage, and a Sandbox purchase never uses paid coverage.

### 1.2 Example (same as docs/128 §2.3)

| When | What happens | Plans shows |
|---|---|---|
| 10 Feb | Store paid to 15 Mar. "Seat · 1 month" offered for 10 Feb → 10 Mar. The Owner buys; Apple holds the charge (Ask to Buy). | — |
| 12 Feb | A website proof that had opened access while it was reviewed is refused, and its months are taken back: paid to 1 Mar. | — |
| 14 Feb | Apple charges. The term would be 14 Feb → 14 Mar, which does not fit before 1 Mar: **held**. | "A 1-month seat was charged on 14 Feb but has not started… It starts as soon as this store is paid until at least 14 Mar, and then runs its full 1 month — 14 Feb to 14 Mar if that happens today." Plus the refund button. |
| 20 Feb | The Owner adds 1 month (Apple or Bankily): paid to 1 Apr. In the same transaction, the seat is granted **20 Feb → 20 Mar**. | The seat counts for the store; the notice disappears. |
| (alternative) 16 Feb | Apple refunds the seat. | The notice disappears; a renewal on 20 Feb grants nothing. |
| (after 30 days held) 16 Mar | — | The notice adds the reminder: if you won't renew, ask Apple for a refund. |

### 1.3 Tests

**Unit:**
- the term rule with the Sandbox cap;
- the seat service;
- the mobile `heldLines`/`seatLines` tests;
- the bundle-audit tests.

**Real MySQL (CI step 11, `apple-purchase.mysql.spec.ts`, 7 new tests):**
- shown at once, with the required paid end, the dates and the refund flags;
- an Apple renewal grants the seat automatically for its full month, once (a second renewal and a redelivery grant
  nothing);
- a website payment renewal grants it the same way;
- a renewal too short for a 12-month seat leaves it held;
- refunded while held: a renewal doesn't activate it; a reversal returns it to held and grants it because it now fits;
- Sandbox on production: seat inside capped Sandbox access, `sandbox = 1`, `paid_until` untouched;
- a held Sandbox seat starts when Sandbox access is extended.

## 2. Genuine Sandbox journey on an iPhone (staging)

The genuine journey runs against **staging**, where Sandbox purchases grant paid time as production will. The
production-server Sandbox mode (App Review) is tested on MySQL only. The staging preflight refuses to enable it.

**Before:**
- the setup in §5;
- staging `api.env` with `APPLE_SEATS_ENABLED=1` (staging only);
- a fresh test business owned by a Sandbox tester;
- a TestFlight build pointed at staging.

| Step | On the iPhone | Server state to check (read-only SQL on staging, or the console) |
|---|---|---|
| S1 | Sign up; open Plans; buy **Electronics · 1 month** | one `branch_periods` row `source=apple`; `paid_until` = start + 1 month; `apple_transactions.status=granted` |
| S2 | Seat section: 1 month offered with its dates; 3 and 12 months say renew first | `seat-offers`: `[1 ✓, 3 ✗, 12 ✗]` |
| S3 | Buy **Seat · 1 month**; the confirmation shows the dates | one `seat_allocations` row: `kind=seat`, `status=granted`, `monthly_amount=0`, the dates shown, `apple_transaction_id` set |
| S4 | Add staff to fill the seat | the seat limit is the store's included seats + 1 |
| S5 (held) | Sandbox tester with **Interrupted Purchases** on (App Store Connect → Sandbox → tester). Start **Seat · 1 month** and stop at the interruption. With the one staging console administrator, refuse a website proof that had opened time on this store, so its months are taken back. Complete the interrupted purchase. | `apple_transactions.status=rejected`, `reject_reason=seat_coverage_changed`; Plans shows the held notice and the refund button |
| S6 (renewal) | Buy **Electronics · 1 month** again | in the same request the held seat becomes `granted`, with a `seat_allocations` row starting at that moment for 1 month; the notice is gone |
| S7 (refund while held) | Repeat S5, then tap **Ask Apple for a refund** and submit in Apple's sheet | Apple's REFUND notification sets `status=refunded`; a later store purchase grants nothing |
| S8 (restore) | Delete and reinstall; sign in; Restore purchases | nothing is granted twice; held, refunded and granted purchases are reported as they are |
| S9 | Run `APPLE_SANDBOX_TESTS=1 … apple-sandbox.integration.spec.ts` with IDs from S1/S3/S7 | real signatures, history and refund records verified |

**Honest limits:**
- S5 depends on Apple's Interrupted Purchases setting delivering the charge after the interruption. If it doesn't,
  the held path is proven on MySQL only, not on a device.
- S7 depends on Apple's Sandbox completing a refund request. If the Sandbox doesn't, App Store Connect can send a test
  notification, but only a `TEST` type: the REFUND path is then proven on MySQL only.
- None of S1–S9 has been run yet.

## 3. D5 — reversal of a refunded Apple term: two options side by side (NOT built; for a choice)

Common to both options:
- **Days owed = the removed, unused duration**, in days:
  - the whole term, if refunded before it started;
  - the original end minus the refund instant, if refunded during it.

  Days, not calendar months, so a restoration can't grow or shrink at a month end.
- **Other payments' dates are never changed** by a reversal: agreed dates, or dates the Owner moved.
- **No duplicate restoration.** A reversal acts only on a `refunded` transaction and moves it back in one database
  transaction; Apple's second `REFUND_REVERSED` finds it not refunded and does nothing. Each restored range is stored
  as (transaction, segment number), unique, so a retry cannot add a second range.

**Option 1. Split across free time.** The owed days are placed from the reversal instant into the free gaps between
existing terms, in order. Access returns at once if there is a gap now.

**Option 2. One continuous term.** The owed days are placed as one block, starting at the end of the last unaffected
paid term (or at the reversal instant, if that is later). Access returns only when that block starts.

### 3.1 Examples (2027 unless shown)

| # | Situation | Days owed | Option 1: split | Option 2: one block |
|---|---|---|---|---|
| E1 | Paid to 1 Feb. T_A Apple 3 m **1 Feb → 1 May**. T_B Bankily 1 m **1 May → 1 Jun**. T_A refunded 25 Jan (before start); **reversed 10 Feb**; no move. | 89 (1 Feb → 1 May) | **10 Feb → 1 May** (80) + **1 Jun → 10 Jun** (9) | **1 Jun → 29 Aug** (89) |
| | Access right after the reversal | | open from 10 Feb | still locked until T_B starts on 1 May |
| | The Owner sees | | "Apple restored your 3-month purchase: 10 Feb – 1 May and 1 Jun – 10 Jun (89 days). Your Bankily month stays 1 May – 1 Jun." | "Apple restored your 3-month purchase as 1 Jun – 29 Aug (89 days). Your store is closed until 1 May; you can start the Bankily month earlier." (the D5 offer stays available for T_B) |
| E2 | As E1, but refunded **25 Feb**, during T_A (used 1 → 25 Feb); **reversed 10 Mar**; no move. | 65 (25 Feb → 1 May) | **10 Mar → 1 May** (52) + **1 Jun → 14 Jun** (13) | **1 Jun → 5 Aug** (65) |
| | Access right after the reversal | | open from 10 Mar | locked until 1 May |
| E3 | As E1, but the Owner had moved T_B to **1 Feb → 1 Mar** on 25 Jan; reversed 10 Feb. | 89 | **1 Mar → 29 May** | **1 Mar → 29 May** (the same: T_B is the last paid term) |
| | Access right after the reversal | | open throughout (T_B, then T_A) | open throughout |
| E4 | Several later terms: T_B 1 May → 1 Jun, T_S Sedad 3 m 1 Jun → 1 Sep, T_C Apple 1 m 1 Sep → 1 Oct. T_A refunded 25 Jan; reversed 10 Feb; no move. | 89 | **10 Feb → 1 May** (80) + **1 Oct → 10 Oct** (9) (no gap between 1 May and 1 Oct) | **1 Oct → 29 Dec** (89) |
| E4′ | As E4, but all three were moved earlier (T_B 1 Feb → 1 Mar, T_S 1 Mar → 1 Jun, T_C 1 Jun → 1 Jul). | 89 | **1 Jul → 28 Sep** | **1 Jul → 28 Sep** |
| **E5 month end** | Paid to **31 Jan**. T_A Apple 1 m **31 Jan → 28 Feb** (calendar month, clamped: 28 days). T_B Bankily 1 m **28 Feb → 28 Mar**. T_A refunded 20 Jan; **reversed 5 Feb**. | 28 | **5 Feb → 28 Feb** (23) + **28 Mar → 2 Apr** (5) | **28 Mar → 25 Apr** (28) |
| | Why days | | | Restoring "1 month" from 28 Mar would give 28 Mar → 28 Apr, **31 days** for a 28-day term: 3 days created from nothing. Days prevent it. |
| **E6 leap year (2028)** | Paid to **31 Jan 2028**. T_A Apple 1 m **31 Jan → 29 Feb 2028** (29 days). T_S Sedad 3 m **29 Feb → 29 May 2028**. T_A refunded **15 Feb 2028** (during); **reversed 1 Mar 2028**; no move. | 14 (15 Feb → 29 Feb 2028) | no gap until 29 May, so **29 May → 12 Jun 2028** | **29 May → 12 Jun 2028** |
| | Access right after the reversal | | open (T_S runs) | open (T_S runs). Locked only 15 → 29 Feb, while the refund stood. |
| E6′ | As E6, but the Owner moved T_S to **15 Feb → 15 May 2028** on 15 Feb. | 14 | **15 May → 29 May 2028** | **15 May → 29 May 2028** |
| E7 leap, 12 months | T_A Apple 12 m bought for **29 Feb 2028 → 28 Feb 2029** (clamped: 365 days, not 366). Refunded before start; reversed after 29 Feb 2028; no other terms. | 365 | from the reversal instant, 365 days | from the reversal instant (no later term), 365 days |

### 3.2 Side by side

| | Option 1: split | Option 2: one block |
|---|---|---|
| Access right after the reversal | returns at once when a gap exists now (E1, E2, E4, E5) | returns only when the block starts (E1, E2: months later) |
| Other payments' dates | unchanged | unchanged |
| Restored ranges | possibly two or more per transaction (needs the segments table) | always one (fits the current `branch_periods` row, re-dated) |
| What the Owner reads | two date ranges for one purchase | one range, possibly far ahead |
| Interaction with the D5 move offer | gaps are filled, so fewer offers are needed | gaps remain, so the Owner may still move later terms earlier |
| Duplicate protection | refunded → reinstated once; unique (transaction, segment) | refunded → reinstated once; one row |

No recommendation is built in. Option 1 gives access back soonest. Option 2 is simpler to read and to store.

## 4. Bundle audit: "additional seat" on the authorized Plans screen

- **What was wrong.**
  - The source-level boundary test (`lib/access-boundary.test.ts`) already exempts the Plans screen's own `plans.*`
    keys.
  - The bundle audit (`scripts/audit-bundle.js`) reads every string of the shipped bundle at once, so the same Plans
    sentences were flagged. The Arabic part of its price rule matches the plain phrase «مقعد إضافي» even with no
    price.
  - So the audit was incorrectly flagging the authorized screen, and the earlier rewording only hid a legitimate paid
    feature.
- **Fix** (mobile `cb63209`):
  - Only the "price of the app's own access" check skips the Plans catalogue sentences, read from the three
    catalogues.
  - A sentence carrying a written amount (digits with MRU, أوقية or ouguiya) is never exempt.
  - The same words anywhere else are still found. New tests prove "Additional seat: 100", «مقعد إضافي للموظف الجديد»,
    «لكل مقعد شهريًا» and a Plans sentence with "100 أوقية" are all caught.
- **Wording restored** (`9a60d13`): Arabic «مقعد إضافي في هذا المتجر», English "Additional seat at this store".

## 5. Still needed for the device test and staging (no secret values)

The account and credential list in docs/128 §6 still applies. In addition:

| # | Who | What |
|---|---|---|
| 1 | You | On at least one Sandbox tester, enable **Interrupted Purchases** for S5 (App Store Connect → Users and Access → Sandbox → the tester) |
| 2 | You | Staging `api.env`: `APPLE_SEATS_ENABLED=1`, **on staging only**, for the device test |
| 3 | You | Go-ahead for a staging deployment of `apple-iap`: migrations 0139–0143, the sign-up code, the seat code |
| 4 | You | The rotated Brevo key and a verified sender domain for the email tests (docs/127 §3) |
| 5 | You | Read the Mauritania storefront prices in App Store Connect before any product price is saved (docs/128 §1) |
