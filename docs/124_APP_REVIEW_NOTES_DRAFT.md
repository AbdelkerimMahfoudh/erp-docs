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

**Sign-up (in the app).** Join → store name, owner name, then **Verify by WhatsApp** (phone number, code on
WhatsApp) **or Verify by email** (email address, code by email; no phone number needed) and a password → a 6-digit code
→ the business is created with its first store and a **free 7-day trial on that first store**. Each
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
- Extra seat at a store, one seat per purchase — 1, 3 or 12 months (`…seat.*`) [only if D3, seat duration, is settled before submission]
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

**Review access.** Two ways, neither needs anything from us:
- **Sign in** to the prepared account: email `[review email]`, password `[review password]`.
- **Or create a new business** in the app: Join → … → *Verify by email*, with any address you can read. The 6-digit
  code arrives by email within a minute; it expires after 10 minutes and works once. Then add a store and buy it with
  your sandbox account. Sandbox purchases on our server open the store for up to 14 days and are not counted as paid
time; otherwise they behave exactly like real purchases. [Prepared business sign-in, per §3.2, if D6 is accepted.]

## 3. Reviewer access (D6/D7)

### 3.1 What the reviewer can do — a fresh account and its first purchase

The reviewer can test the whole journey on the App Store build, with no test-account switch:

1. **Sign up** in the app (a new business) and verify it — see §3.3 for how the code reaches the reviewer.
2. The first store starts its **7-day trial**.
3. **Add a store** (Store list → Add a store). It opens *Not opened yet*.
4. **Buy** its first months in Plans and access with the **sandbox** Apple account App Review uses.
5. The store opens; **Restore purchases** shows the purchase as already recorded.

For depth, the prepared business (§3.2) shows what a fresh account cannot: a store paid on the website, an ended
store, partner features, data.

### 3.2 Prepared business (optional, D6)

An ordinary business ("Dukan Review", `is_test = false`) created through normal sign-up a few days before submission,
with: a store on its trial; a money-agent store paid on the website for one month; an ended store; sample data; a second
review business as a partner; an Owner and a cashier login. The existing Dukan-test / Test-boutique business is not used
and not changed.

### 3.3 Verification for App Review — options (D7: **A chosen** by the owner 2026-12-08, implemented on the branches)

Sign-up today requires a WhatsApp number (since 0099) and sends a 6-digit code there. A reviewer has no access to a
number we control and may have no WhatsApp. No universal fixed code and no hidden bypass are acceptable. Options:

| | How | Real verification? | What it needs | Weakness |
|---|---|---|---|---|
| **A. Email code** | Sign-up accepts an email address instead of a WhatsApp number; the 6-digit code goes by email (the email channel and its verification template already exist; Brevo SMTP is configured for production). | Yes — the reviewer receives a code at their own address | A product decision to allow email-only Owners again (0099 made WhatsApp mandatory); WhatsApp messages then do not reach that Owner until they add a number | Email delivery to Apple's addresses must be checked; Owners could avoid giving a WhatsApp number |
| **B. Reserved review number with a one-time code** | The Super Admin, in the console, reserves ONE phone number for review and issues a single-use code for it, valid for N days; the review notes give both. Signing up with that number accepts that code (and only that one, once); every other number is unchanged. Audited, visible in the console, revocable. | Verification of a number we own, by a code we issued — documented, not hidden | Console screen + one table; issue just before submission; revoke after | The code is a credential in the notes (App Review notes are private to Apple); one sign-up per code |
| **C. Reviewer's own WhatsApp** | Notes ask the reviewer to use a number with WhatsApp | Yes | Nothing | Unreliable: reviewers often cannot, and reject for it |
| **D. SMS fallback** | Send the code by SMS when WhatsApp fails | Yes | An SMS provider able to reach international numbers | Cost, deliverability, a new channel for every customer |
| **E. Demo video + prepared account only** | Reviewer signs in to §3.2; sign-up shown on video | No — sign-up is not tested | Nothing | What the owner asked to avoid |

**Decision (owner, 2026-12-08): A**, as a normal option for every customer, not a reviewer route.

What was built (backend `apple-iap`, mobile `apple-iap`; not deployed):
- Sign-up offers **Verify by WhatsApp** (default; what every released build sends) or **Verify by email**.
- By email: the email is required and **no phone number is taken**. Reason: the phone number is the business's unique
  WhatsApp identity and carries a WhatsApp consent. Storing an unproved number would let anyone claim someone
  else's number, and would record a consent nobody proved. The Owner adds and verifies a WhatsApp number later from the
  account; until then WhatsApp messages (summaries, reminders) do not reach them, and they are shown in the app instead.
- Same code service as WhatsApp: 6 digits, 10-minute expiry, single use, 6 attempts, at most 5 sends per hour, stored
  hashed. Refused with nothing saved when no email provider is on. Audited: `registration.verification_sent` and
  `registration.verified`, each with the channel only (never the code or the address).
- Verified locally end to end (2026-12-08): email sign-up → code by email (dev outbox) → Owner signed in, trial running.

**Prepared review account (D6), no code issued by us:** we sign it up ourselves, before submission, through the same
*Verify by email* flow, with a mailbox we control, and set its password. Apple signs in with email + password: password
sign-in on a new device asks for no code. Its first store's 7-day trial will have ended by review time, which is what
lets the reviewer see a purchase open a store.

**Blocker:** production email is `EMAIL_CHANNEL=disabled` (last recorded; Brevo SMTP key to be rotated). Until it is
`smtp`, the server refuses an email sign-up up front. Set and prove it before submission.

### 3.4 Restrictions to state in the notes (sandbox on production)

The notes say, plainly:
- Purchases made with a sandbox Apple account are accepted by our production server and open the store immediately, as
  a real purchase would, through the same purchase process.
- Because they cost nothing, sandbox purchases give **Sandbox access**: at most 14 days from the purchase, whatever
  months were bought, and they are never counted as paid time. A store bought in sandbox shows its access date like any
  other.
- Nothing else differs: no test mode, no hidden switch, no separate build.

## 4. Checks before submission

- [ ] Every row of docs/123 §1 (F1–F8) is described above or removed from the build.
- [ ] The build has no screen missing from §2 (walk `mobile/app/` route list against §2).
- [ ] WhatsApp list matches the approved Meta templates and the senders set in production.
- [ ] Sandbox purchase, restore and a website-paid store verified on the build the reviewer gets.
- [ ] Production has `APPLE_ACCEPT_SANDBOX=1` (§3.4) and the Server Notifications URLs are set.
- [ ] Branch entitlements enforced in production (docs/123 §4.5), so a bought store opens and a locked one stays locked.
- [ ] Production `EMAIL_CHANNEL=smtp` with a rotated Brevo key; an email sign-up proved with an address we do not otherwise use (including an iCloud address).
- [ ] Prepared review account created by email sign-up; email + password in the notes; signs in on a fresh device.
- [ ] Screenshots of Plans and access, a locked store and Restore purchases attached to the IAP products.
