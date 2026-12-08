# 124 — App Review notes for Dukan ERP 1.1.0 (DRAFT, 2026-12-08)

Status: **draft for the owner. Not submitted.** For the build that adds Apple In-App Purchase (docs/123). Text in §2 is
what goes into App Store Connect → App Review Information → Notes; §3 is the reviewer access we must prepare; §4 checks
the notes against the build before submission.

Why so complete: build 8 was refused under 5.6 without Apple naming the feature. Our **hypothesis** (docs/123 §1, not
confirmed by Apple) is that Add store / extra seats unlocked outside the app, money-agent features, and WhatsApp
messages about access were not described. These notes describe everything, and the reviewer sees the same billing
states a customer sees.

## 1. Rules for these notes

- Every screen a customer can reach is named (2.3.1(a), 2.5.19). If a feature is added to the build, it is added here.
- No test-account bypass: the review business is an ordinary business (`is_test = false`), with real states — a trial,
  a locked store, a store paid on the website, an expired store — and real Apple sandbox purchases.
- Website payments (Bankily/Sedad on dukan.tsxmr.com) are disclosed as such: every item they sell is also sold in the
  app through In-App Purchase (3.1.3(b)); the app never links to, names or prices the website (3.1.3).
- WhatsApp messages are listed with what they say and when (communication outside the app, 3.1.3).

## 2. Notes (to paste; EN)

**What the app is.** Dukan ERP is a management app for electronics shops and mobile-money agent counters in
Mauritania. The shop's Owner and staff use it; customers of the shop never do. Languages: English, French, Arabic.

**Sign-up (in the app).** Join → business name, owner name, phone number, password → a 6-digit code sent to that
number on WhatsApp → the business is created with its first store and a **free 7-day trial on that first store**. Each
additional store has no trial. [How the reviewer tests sign-up: see Review access.]

**Each store is subscribed separately**, by activity:
- *Electronics store* — stock by IMEI / serial / barcode, receiving (single and quick), selling (single and quick),
  returns and return policy, prices, catalogue, transfers between stores, imports, repairs (maintenance), consignments
  and loans with partner businesses, expenses, the daily cash closing (the store's business day opens at 06:00
  Nouakchott; Sell and Receive ask to open the day first), discrepancies, outstanding balances, analytics and reports.
- *Mobile-money agent counter* — the Agent tabs: transactions (deposits, withdrawals, transfers by provider), provider
  float positions, rebalancing, money balances, agent reports.
- *Both* — everything above in one store.
- Common to all: team and roles, approvals, acting Owner, alerts and notifications, devices, settings, appearance,
  names, account deletion (More → Account).

**In-App Purchases (all non-renewing subscriptions; nothing renews automatically).** In *Plans and access* the Owner
sees each store's state and paid-until date, then buys more time for that one store:
- Electronics store — 1, 3 or 12 months (`mr.tsxmr.dukanerp.store.electronics.1m/.3m/.12m`)
- Money-agent store — 1, 3 or 12 months (`…store.agent.*`)
- Store doing both — 1, 3 or 12 months (`…store.both.*`)
- Extra seat at a store — 1, 3 or 12 months (`…seat.*`) [only if D3/D4 settle before submission]
A purchase made while a store is paid adds its months after the current end; the app shows that end before Apple's
sheet opens. A new store added in the app opens **locked** and is opened by buying its first months. *Restore
purchases* is in Plans and access; access is kept on the Dukan account, so signing in on another device shows it.

**Access bought outside the app.** A business may also pay on our website (local mobile-money). Those terms appear in
the app as paid time on the store. The same terms are sold in the app as above. The app has no link, price or
instruction for the website.

**WhatsApp messages** (only to a phone number the Owner verified; all can be switched off in Notification settings
except the sign-up code):
- sign-up / sign-in verification code;
- *trial started* (welcome, trial end date; contains a link to our website);
- *access ending* reminders and *access ended*;
- *store ready* when a new store opens;
- daily and monthly business summaries (text, or a PDF report when amounts are included).
None of them asks to pay inside the app or links into it.

**Review access.** [§3 — filled in once D6/D7 are decided.]

## 3. Reviewer access (D6/D7 — to prepare at release, not now)

Proposed, without any bypass of billing:

- A new ordinary business, "Dukan Review", created through the normal sign-up on a TSX-MR phone number the owner
  controls, **a few days before submission** (so the trial still runs when review starts — review has taken up to
  14 days, so the notes also say what an expired trial looks like and how to buy).
- Stores, with real entitlements:
  1. *Review Electronics* — first store, on its trial;
  2. *Review Agent* (money agent) — paid on the website for 1 month by the owner (shows external access in iOS);
  3. *Review Both* — added in the app, **locked**, to be bought with a sandbox account;
  4. one store whose access has ended, to show the ended screens and renewal.
- Sample data in each store (stock, sales, a closing, agent transactions, a loan and a consignment with a second
  review business so partner features have something to show).
- Sign-in for the reviewer: Owner phone + password of "Dukan Review", plus a second user (a cashier) to show roles.
- **D7 — testing sign-up without our WhatsApp:** options (a) the reviewer uses the prepared business only and we
  describe sign-up with screenshots; (b) a reviewer-only fixed verification code for one documented phone number
  (affects verification only, never billing). Recommended: (a), unless Apple asks.
- Purchases: App Review buys with sandbox accounts against the production server. Implemented on `apple-iap`:
  with `APPLE_ACCEPT_SANDBOX=1` production also verifies Sandbox-signed transactions, and grants them **only** to the
  businesses in `APPLE_SANDBOX_COMPANY_IDS` (the review business). A TestFlight tester's free sandbox purchase on any
  other business is recorded and refused (`sandbox_not_allowed`). The reviewer still goes through the real purchase.
- **Untouched:** the existing Dukan-test / Test-boutique business stays as it is (test flag, banner). It is not used
  for review.

## 4. Checks before submission

- [ ] Every row of docs/123 §1 (F1–F8) is described above or removed from the build.
- [ ] The build has no screen missing from §2 (walk `mobile/app/` route list against §2).
- [ ] WhatsApp list matches the approved Meta templates and the senders set in production.
- [ ] Sandbox purchase, restore and a website-paid store verified on the build the reviewer gets.
- [ ] Production has `APPLE_ACCEPT_SANDBOX=1` and the review business in `APPLE_SANDBOX_COMPANY_IDS` (§3); the
      Server Notifications URLs are set.
- [ ] Screenshots of Plans and access, a locked store and Restore purchases attached to the IAP products.
