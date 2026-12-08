# 123 — Apple In-App Purchase, iOS registration, and an honest App Review (draft for the owner, 2026-12-07)

Status (2026-12-08): **D1 decided (non-renewing). Backend groundwork on erp-backend branch `apple-iap` (draft PR, not
merged, not deployed). Nothing submitted to Apple.** Prices (D2), seat dating (D3/D4), refund dating (D5) and the
review business (D6) are still open. Product IDs below are proposals until created in App Store Connect.

Review notes for the next submission: [docs/124](124_APP_REVIEW_NOTES_DRAFT.md).

## 0. Why

- Build 6 was refused under **3.1.1**: business registration led to access paid outside the app.
- Build 8 removed registration and was refused under **5.6**, "hidden features", without naming them.
- The goal: registration back in iOS, a 7-day trial on the first store, **Apple In-App Purchase** for every paid store,
  store term and seat, **Bankily/Sedad on the website kept**, and both kinds of purchase working on the same account.

## 1. Findings: build 8 compared with the App Review notes

> **Hypothesis, not a confirmed cause.** Apple's 5.6 message named no feature. The table lists what build 8 does that
> the notes did not describe; F1/F2 are our best guess at what Apple meant. Nothing here is confirmed by Apple, and the
> fix (§1 "Fix", docs/124) is to describe and sell everything honestly, whichever item it was.

Build 8 = mobile `post-build4` around `47fe172` (2026-11-15, "the app only signs in on iOS"). No Expo over-the-air
updates are configured (`expo-updates` is absent), so the reviewer ran exactly that bundle. Nothing differs by
language. The dev gallery (`app/dev/gallery.tsx`) redirects away in release builds. No hidden gestures exist.

What the notes said: an electronics-shop tool (stock by IMEI/serial/barcode, sales, returns, expenses, cash closing);
"no purchase in the app… access, including each additional store, is arranged between the business and TSX-MR outside
the app… no purchase button, price, link or instruction to pay".

| # | Behaviour in build 8 | Who sees it | Disclosed? | Risk |
|---|---|---|---|---|
| F1 | **Add store** (`select-branch` → `branch-new`): creates a store "pending activation"; "the activation instructions are sent to your verified WhatsApp number". The store opens after a payment approved outside the app. | Owner, iOS | No | **High.** A paid digital unlock done outside the app, plus steering to WhatsApp. Most likely what Apple calls "hidden". |
| F2 | **Extra seats** requested in Team, activated after a payment outside the app. | Owner | No | High, same mechanism. |
| F3 | **Mobile-money agent counters** (`activity` `money_agent` / `both`): Agent tabs, transactions, providers, float, rebalance, money balances. | Only businesses whose store has that activity | No | High. A whole product line the reviewer probably never saw. **Verify the Dukan-test store's activity.** |
| F4 | Loans, consignments and partners (a network between businesses), maintenance/repairs, imports, transfers, approvals, analytics, acting Owner. | By role and data | No | Medium: real features, not described. |
| F5 | The demo is a **test business**: a "Test business — for testing only" banner, a permanent access state, no countdown, no renewal banner, no access-ended screens. Consignment partner search shows only other test businesses. | Reviewer only | No | Medium: the reviewer sees a different lifecycle from a customer. |
| F6 | WhatsApp messages about access and payment: `dukan_trial_started` (button to `dukan.tsxmr.com/subscription`), renewal reminders, subscription expiry, branch activation ready, daily and monthly summaries. | Customers who consented | No | Medium: allowed outside the app (3.1.3), but must be disclosed. |
| F7 | Registration exists on Android and is hidden on iOS (`APP_SIGNUP_ENABLED = Platform.OS !== 'ios'`). | Platform | Partly | Low once registration is restored on iOS. |
| F8 | Sell and Receive wait until the store's business day is opened (day gate, 06:00 Africa/Nouakchott). | Everyone | No | Low: a reviewer may see "open the store first". Describe it. |

Guidelines that apply: **2.3.1(a)** (every feature described specifically in the notes), **2.5.19** (no hidden,
dormant or undocumented features), **3.1.1** (digital unlocks use In-App Purchase), **3.1.3** (no in-app steering to
other ways to pay; communications outside the app are allowed), **3.1.3(b)** (website purchases may work in the app
only if the same items are also sold through In-App Purchase). **3.1.3(c)** does not apply: it is for apps sold only
to organisations for their employees, and Dukan ERP is sold to shops through the store.

**Fix:** sell every paid item (store term, new store, extra seat) in the app through Apple; describe every feature in
the notes; give the reviewer a normal (non-test) review business with one store of each activity, a running trial and
an expired store to buy; list every WhatsApp message.

## 2. Business model kept as it is (`billing/period-offers.ts`, docs/122)

- Each store is its own subscription: its own start, end, grace and history (`branch_entitlements`, `branch_periods`).
- Terms: 1, 3 or 12 months. Prices in MRU:

  | Store type | 1 month | 3 months | 12 months |
  |---|---|---|---|
  | Electronics | 600 | 1 500 | 5 000 |
  | Money agent | 300 | 900 | 3 600 |
  | Both | 800 | 2 400 | 9 600 |
  | Extra seat (per store) | 100 | 300 | 1 200 |

- One included seat per store; extra seats are bought per store.
- The 7-day trial is for the **first store only**. Additional stores open locked and start at payment.
- A payment on a running store starts at that store's current end (nothing already paid is lost). A first store paid
  during its trial starts at the trial's end.

## 3. StoreKit product model

### 3.1 Why not auto-renewable subscriptions

- Apple allows **one active subscription per subscription group** for a customer.
- An Owner can hold several stores of the **same type** with **different end dates**, plus seats per store.
- With auto-renewal, each store would need its own group ("store slot 1, 2, 3…"). The app would have to map slots to
  stores, slots would run out, and several renewals would appear on the customer's Apple bill with no store name.
- Auto-renewal also differs from the prepaid model: Bankily/Sedad terms do not renew, and a website term could not
  pause an Apple renewal. The customer would be charged twice for overlapping time unless they cancelled in iOS
  Settings, which the app cannot do for them.

### 3.2 Recommended: non-renewing subscriptions

A non-renewing subscription is a fixed-duration purchase that can be bought again at any time. The server decides
what it is for and when it ends.

| Product ID (proposal) | Type | What it buys |
|---|---|---|
| `mr.tsxmr.dukanerp.store.electronics.1m` / `.3m` / `.12m` | Non-renewing | One electronics store, 1/3/12 months |
| `mr.tsxmr.dukanerp.store.agent.1m` / `.3m` / `.12m` | Non-renewing | One money-agent store |
| `mr.tsxmr.dukanerp.store.both.1m` / `.3m` / `.12m` | Non-renewing | One store doing both |
| `mr.tsxmr.dukanerp.seat.1m` / `.3m` / `.12m` | Non-renewing | One extra seat at one store |

That is 12 products. Each purchase is **one store or one seat**. Several stores are several purchases in a row.
Several seats are bought one at a time (or as consumable seat packs, if a decision asks for it; see D4).

- **Renewal:** none automatic. The app shows each store's end and offers "Add 1/3/12 months". The existing reminders
  (app banner at 3, 2 and 1 days) remain. No WhatsApp message points to a purchase in the app.
- **Cancellation:** nothing to cancel. The term simply ends.
- **Restore:** the Dukan account is the source of truth; see §4.2.
- **Price in storefronts:** Apple sells in the storefront's currency at its price points. The Mauritania storefront's
  currency must be confirmed in App Store Connect (likely USD). Nearest points to today's MRU prices are listed in §6;
  the owner chooses.

### 3.3 Worked example (two stores, one extra seat)

Owner registers in iOS on 7 December:
1. Store A (electronics) opens with the trial: 7 → 14 December.
2. Owner adds Store B (money agent) in the app. It opens **locked**, no trial.
3. In the app the Owner buys `store.agent.1m` for B. B opens **now**: 7 December → 7 January.
4. Owner buys `store.electronics.3m` for A **during the trial**. A's paid term starts at the trial's end:
   14 December → 14 March. The trial is not shortened.
5. Owner buys `seat.3m` at A. Under the recommended rule (D3a) the seat runs **3 months from purchase**:
   7 December → 7 March, on its own date.
6. On 1 January the Owner pays **3 months for B on the website** (Bankily). B is still running, so the website term
   starts at B's end: 7 January → 7 April. The iPhone shows B paid to 7 April, with both payments in its history.
7. On 20 January Apple refunds the seat purchase. What happens to the seat depends on D3/D4/D5 (§4.3); nobody is
   ever deleted, and the existing over-limit rule decides who must be reassigned.

No coverage is charged twice: each purchase adds its months after the target's current end, and the app always shows
that end before the Apple sheet opens.

## 4. Server design (backend, implemented on `apple-iap`)

Code: `src/billing/apple/` and `src/billing/apple-products.ts`; migration 0139. Endpoints (Owner, `settings.manage`):
`POST /v1/billing/apple/intents`, `POST /v1/billing/apple/transactions`, `POST /v1/billing/apple/restore`,
`GET /v1/billing/apple/transactions`; public `POST /v1/billing/apple/notifications` (Apple-signed).

- **Purchase intent:** before the Apple sheet the app asks for an intent with the product and the target (a store or a
  waiting store request). The server checks the target belongs to the caller's business and the product matches the
  store's activity, and returns a fresh `appAccountToken` (UUID). Seats are refused until D3/D4.
- **Verify:** every signed transaction (from the app, a restore or a notification) is verified with Apple's App Store
  Server Library: certificate chain to Apple's root, bundle ID, environment. Without that configuration the server
  refuses every purchase (503), so an unconfigured server grants nothing.
- **Binding:** the grant always follows the intent the token belongs to — its business, its store, its months. Who
  delivers the transaction does not matter; a transaction delivered by another business is never granted to it.
- **Exactly once:** `apple_transactions.transaction_id` and `branch_periods.apple_transaction_id` are unique. Any
  number of deliveries, in any order, at the same moment, produce one period. Two simultaneous deliveries can deadlock
  on the store's row lock; the loser retries and finds the winner's record (tested on MySQL).

### 4.1 Late, pending and interrupted purchases

Apple's `purchaseDate` is the date Apple **charged** the customer (StoreKit documentation). A charge can arrive long
after the intent: Ask to Buy approved days later, a pending payment method, the app killed after paying, a phone
offline. So:

- The intent's 24-hour `expires_at` only limits how long the app may **start** a purchase with that token (the app asks
  for a fresh intent each time). It is **not** checked when a paid transaction arrives.
- A second charge on an already-used intent (the app reused a token) is a separate payment for the same store and is
  granted as one — each transaction once.
- A store request opened meanwhile by a website payment: the Apple charge still adds its months to the store the
  request became, after the website term (tested).
- A transaction that cannot be granted (no intent for its token, product mismatch, store gone, refunded before
  arrival) is recorded `rejected` with its reason and is **looked at again on every later delivery** — a rejection is
  never final, and support can repair the cause and redeliver. It is never guessed onto a business.
- The app sends unfinished transactions at every launch (`Transaction.unfinished`, `Transaction.updates`) and calls
  `finish()` only after the server's 200. Apple's `ONE_TIME_CHARGE` notification delivers the same transaction
  server-to-server even if the app never opens again.

### 4.2 Restore (non-renewing subscriptions)

Apple's documentation (read 2026-12-08): `Transaction.currentEntitlements` holds only **the latest transaction for each
non-renewing product**, and `Transaction.all` does not list non-renewing subscriptions. The device is therefore not a
complete record, and Apple expects the app to restore non-renewing access from its own server. Ours:

1. **Access lives on the Dukan account.** Reinstalling, a new phone, or signing out and back in shows every store's
   paid end from the server — nothing to restore.
2. **Restore purchases** (Owner) sends every signed transaction StoreKit still holds to `POST /billing/apple/restore`.
   Each is recorded once (already-granted ones come back `fresh: false`). Another business's transaction comes back only
   as `not_yours` and grants nothing.
3. Then, when the In-App Purchase key is configured, the server asks **Apple's Get Transaction History (v2,
   `productTypes=NON_RENEWABLE`)** for everything the same Apple account bought, anchored on a transaction already on
   record for **this** business (a business with none cannot query anyone's history). This recovers older purchases of
   the same product that the device no longer shows.

**The app killed after Apple charged, nothing ever saved on our server** (tested on MySQL). The first trusted
transaction comes from whichever arrives first: (a) at the next launch StoreKit returns the unfinished transaction and
the app delivers it; (b) Apple's `ONE_TIME_CHARGE` notification reaches the server with no app at all; (c) Restore
purchases sends the device's latest transaction of that product. Each is verified, matched to the business by its
`appAccountToken`, and recorded; from then on the server asks Apple's history, anchored on that record, for any older
purchase of the same product.

### 4.3 Refunds and refund reversals — proposal, not implemented (D5)

Today the server **records** a refund (`apple_transactions.status = refunded`, `branch_periods.refunded_at`) and a
reversal (both cleared), once each, but **does not change access**. That is unfinished: it waits for D5.

Proposed rule (D5a): when a period is refunded, **rebuild that one store's timeline** from its periods that are not
refunded, in their original order, each keeping its full length; a period that had already started cannot start
before the refund date. Nothing else moves: other stores, the trial, seats, and website payments keep every day they
paid for. A reversal puts the period back and rebuilds the same way, appending it after the current end if the
timeline moved meanwhile (it never shortens anything paid since).

Examples (store A paid to 1 January before each example; R = refund date):

| # | Purchases on store A | Refunded | D5a: after the refund | After a reversal |
|---|---|---|---|---|
| E1 | Apple 1 m (1 Jan–1 Feb), then Apple 3 m (1 Feb–1 May) | first Apple, R = 15 Dec | Apple 3 m pulled to 1 Jan–1 Apr | back to 1 Jan–1 Feb + 1 Feb–1 May |
| E2 | Apple 1 m (1 Jan–1 Feb), then Bankily 3 m (1 Feb–1 May) | Apple, R = 15 Dec | Bankily keeps its 3 months: 1 Jan–1 Apr | Apple back 1 Jan–1 Feb, Bankily 1 Feb–1 May |
| E3 | Same as E2 | Apple, R = 15 Jan (running) | days used are not clawed back: Apple ends 15 Jan, Bankily 15 Jan–15 Apr | Apple’s 17 unused days appended: Bankily 15 Jan–15 Apr, Apple 15 Apr–2 May |
| E4 | Bankily 1 m (1 Jan–1 Feb), then Apple 3 m (1 Feb–1 May) | Apple, R = 10 Jan | Bankily untouched; store ends 1 Feb | Apple back 1 Feb–1 May |
| E5 | Apple 1 m that opened store B (a waiting request) | Apple, R = 5 days in | B locks at R (it stays, with its data and history; nobody is deleted) | B unlocked again to its original end |
| E6 | Store A and store B, Apple 3 m on each | the one for B | A untouched | B restored |

Alternative (D5b): keep later periods where they are, leaving a gap. Today's entitlement keeps one `paid_until` per
store and cannot represent a gap, so D5b would in practice mean "a refund only shortens the last period" — simpler,
but E1/E2 would keep months nobody paid for. Seat refunds follow the same rule once D3/D4 decide how a seat is dated.

### 4.4 What Apple supports for non-renewing subscriptions (verified 2026-12-08, Apple documentation)

| Apple feature | Non-renewing? | Our use |
|---|---|---|
| Notification `ONE_TIME_CHARGE` | Yes ("consumable, non-consumable, or non-renewing subscription") | Grants (same path as the app) |
| `REFUND` | Yes | Records the refund (access change waits for D5) |
| `REFUND_REVERSED` | Yes ("any In-App Purchase type") | Records the reversal |
| `REFUND_DECLINED` | Yes | Stored, no action |
| `CONSUMPTION_REQUEST` | Yes (any product type) | Stored, no action; answering it is optional |
| `REVOKE` | No: Family Sharing covers only auto-renewables and non-consumables | Handled like a refund if it ever comes |
| `TEST` | — | Logged |
| Get Transaction History v2 | Yes, `productTypes=NON_RENEWABLE` | Restore (§4.2) |
| Get Refund History | All refunded in-app purchases | Support / sandbox test |
| StoreKit `currentEntitlements` | Latest transaction per non-renewing product only | Not relied on |
| StoreKit `Transaction.all` | Not listed for non-renewing | Not relied on |

- **Audit:** every grant and refund keeps Apple's transaction ID on the period and the transaction row.
- **Website side unchanged:** Bankily/Sedad proofs keep their approval flow and write `branch_periods` as today.

### 4.5 Sandbox purchases on the production server (App Review, TestFlight) — implemented

App Review signs up a **fresh** business in the App Store build and buys with a **sandbox** Apple account against the
**production** server; TestFlight testers do the same. A sandbox purchase costs nothing, so it must open the store for
the test without ever becoming paid time. An allow-list of one review business would block exactly what Apple tests
(a new account and its first purchase), so instead:

- **Same purchase logic.** Intent, signature check, binding to the business and store, exactly-once, late delivery,
  restore — the same code path as a real purchase.
- **Separate entitlement.** On the production server (`APPLE_ENVIRONMENT=Production`) a Sandbox-signed transaction
  grants **Sandbox access**: `branch_entitlements.sandbox_until` (migration 0140). It never writes `paid_until`, a
  `branch_periods` row, the business's period end, the store's own-paid fee date, revenue or reports. A real payment
  made later starts **now**, never after Sandbox days.
- **Capped.** Each Sandbox grant runs at most `APPLE_SANDBOX_MAX_DAYS` (default 14) from the moment it is granted,
  whatever the product's months.
- **Switchable.** Production refuses Sandbox transactions unless `APPLE_ACCEPT_SANDBOX=1` (recorded `rejected:
  sandbox_not_accepted`, re-evaluated if switched on later). Development and staging (`APPLE_ENVIRONMENT=Sandbox`) grant
  paid time as production will, so the real rules are tested there.
- **Visible.** The store list returns `sandboxUntil` apart from `paidUntil`; the transaction keeps
  `environment = Sandbox`.

Who can make Sandbox purchases against production: App Review, and people we invite to TestFlight. Anyone with a
TestFlight build could open stores for 14 days at a time without paying — an accepted, bounded exposure while
`APPLE_ACCEPT_SANDBOX=1`; switch it off between reviews if wanted.

Precondition for release: production still runs `BRANCH_ENTITLEMENTS=shadow` (the business-wide period decides), so
per-store purchases only take effect once branch entitlements are enforced. Deciding and deploying that is part of the
release plan, not of this branch.

## 5. iOS app (mobile branch `apple-iap`)

Built on the branch; **not run on a device yet** (needs a development build with StoreKit, see §8).

- **Registration restored on iOS:** `APP_SIGNUP_ENABLED` is on for every build (`lib/app-signup.ts`). Verification,
  the automatic trial on the first store and the welcome stay as on Android.
- **Plans and access** (`app/plans.tsx`, Owner, iOS only; opened from Store access and from a waiting store): every
  store with its activity, state and the date it runs to, shown before anything can be bought; "Add 1 / 3 / 12 months"
  at Apple's price from StoreKit; a confirmation that says where the months go ("active until 14 Jan — the 3 months are
  added after that date") before Apple's sheet opens. Waiting stores are bought the same way. Seats: not offered
  until D3.
- **Purchases are never lost** (`lib/apple-iap/storekit.ts`, `components/billing/ApplePurchaseObserver.tsx`): the server
  intent comes first and its token goes to Apple; a transaction is finished only after the server recorded it; at every
  launch the unfinished ones are delivered again.
- **Restore purchases** at the bottom of Plans and access (device transactions, then Apple's history on the server).
- **Add a store** on iOS says the store is opened by buying its first months in Plans and access; nothing on iOS points
  to WhatsApp, the website or another price (3.1.3). Android keeps today's wording.
- Library: `expo-iap` 6.7 (StoreKit 2). Its Android side links Google Play Billing into the Android build too: check the
  Android manifest before the next Android release (the app does not use it there).
- Open: a store added in the app is an electronics store unless set otherwise; buying an agent or "both" store for a
  waiting request needs the activity chosen when the store is added (today only the website/console sets it).

## 6. Decisions needed from the owner

- **D1. Product model: DECIDED 2026-12-08 — non-renewing subscriptions** (§3.2).
- **D2. Apple prices:** the same as the website, or higher to cover Apple's commission (15% under the Small Business
  Program, 30% otherwise)? Suggested points at about 39.9 MRU per US dollar (to confirm):

  | | 1 month | 3 months | 12 months |
  |---|---|---|---|
  | Electronics | $14.99 | $37.99 | $124.99 |
  | Money agent | $7.49 | $22.99 | $89.99 |
  | Both | $19.99 | $59.99 | $239.99 |
  | Extra seat | $2.49 | $7.49 | $29.99 |

- **D3. Seat dating:** (a) a seat runs its own months from purchase (recommended: matches a fixed Apple price), or
  (b) a seat ends with its store's term (needs prorating, which Apple prices cannot do).
- **D4. DECIDED 2026-12-08 — seats are bought one at a time** (one purchase per seat). Seat *duration* (D3) is still
  open, so the server still refuses seat products.
- **D5. Refund of a stacked term:** remove only the refunded months and pull later terms earlier (recommended), or
  keep later terms where they are.
- **D6. Review business:** a new, ordinary (not test) business for App Review, with one store of each activity,
  sample data, one running trial and one expired store to buy. Accept? (docs/124 §3)
- **D7. DECIDED (owner, 2026-12-08): verify by email (option A),** a normal sign-up option for everyone, built on the
  branches (docs/124 §3.3). The prepared review account signs in with email + password. No billing state is bypassed.

## 7. Steps that need the Account Holder (Apple)

1. Accept the **Paid Applications Agreement**, and complete banking and tax in App Store Connect → Business.
2. Optional: enrol in the **App Store Small Business Program** (15% commission).
3. Create the 12 products (or approve the ones prepared), with their prices, display names and review screenshots.
4. Create an **In-App Purchase key** (App Store Connect → Users and Access → Integrations) for the server.
5. Set the **App Store Server Notifications V2** URLs (production and sandbox).
6. Create **sandbox testers** for testing.

## 8. Testing — three kinds, kept apart

| Kind | File (erp-backend) | Apple | Database | Status 2026-12-08 |
|---|---|---|---|---|
| Unit | `src/billing/apple/apple-purchase.spec.ts` | **Mocked** verifier | Mocked (in memory) | 20 pass |
| Database | `src/billing/apple/apple-purchase.mysql.spec.ts` | **Mocked** verifier (hands back a decoded transaction) | Real MySQL 8.4, all 140 migrations | 16 pass on a local dev database |
| Apple sandbox | `src/billing/apple/apple-sandbox.integration.spec.ts` | **Real** Apple sandbox, real signatures | Dev database | **Not run**: skipped until `APPLE_SANDBOX_TESTS=1` and the Account Holder's key exist |

Only the third proves Apple's side. The first two prove our logic given a verified transaction: exactly once,
concurrent deliveries, late delivery after expiry, a request opened by a website payment first, restore on reinstall,
another device and sign-in, another business's transaction refused, history recovery anchored on our own record, refund
and reversal recorded once, the app killed after a charge with nothing on our server (first trusted transaction, then
history), and Sandbox purchases on production (Sandbox access only, capped, never paid time; refused unless accepted).

Sandbox run (after §7): a sandbox tester buys on a development build → `APPLE_SANDBOX_PURCHASE_ID`; buys the same product
again → `APPLE_SANDBOX_REPEAT_ID`; refunds one from the device (sandbox refund) → `APPLE_SANDBOX_REFUNDED_ID`; then run
the suite. By hand on the device: kill the app after paying and relaunch (recovery), delete and reinstall, sign in on a
second device, Ask to Buy approval after a day (pending → late delivery), and a website (Bankily) payment shown in iOS.

## 8.1 Blockers and open decisions (2026-12-08)

- **Account Holder:** Paid Applications Agreement, banking and tax; the 12 products; the In-App Purchase key; Server
  Notifications V2 URLs; sandbox testers (§7). Until then no genuine Apple test can run.
- **D2** prices, **D3** seat duration (seat purchases are refused by the server meanwhile; D4 decided: one at a time), **D5** refund dating (§4.3),
  **D6** review business (docs/124). **Production email** is `disabled`: email sign-up (D7) needs `EMAIL_CHANNEL=smtp`.
  **BRANCH_ENTITLEMENTS** stays `shadow` until docs/125 is carried out.
- **iOS app:** built on mobile `apple-iap` (§5), not yet run on a device: needs a development build, the products in
  App Store Connect and a sandbox tester.
- **Production entitlements:** `BRANCH_ENTITLEMENTS=shadow` in production; per-store purchases need it enforced (§4.5).
- **Deployment:** nothing deployed; migration 0139 is additive. Production accounts (including Test-boutique / the
  Dukan-test business) untouched.

## 9. Release

A new iOS build (1.1.0) after the backend is deployed. The review notes are rewritten from §1 so that every feature,
every purchase and every WhatsApp message is described.

Mobile tests (branch `apple-iap`): `__tests__/apple-iap.test.tsx` (StoreKit faked: finish only after the server
recorded; nothing finished on no answer / 5xx; unfinished delivered at launch; intent before Apple's sheet; restore
sends every device transaction; the confirmation sentence) and `lib/apple-iap/products.test.ts` (catalogue matches the
server's). Neither touches Apple: the genuine check is the sandbox run on a development build (§8).
