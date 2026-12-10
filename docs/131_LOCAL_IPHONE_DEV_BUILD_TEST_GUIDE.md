# 131 — Local iPhone development build: setup and test guide

Date: 2026-12-10. Branches: backend and mobile `apple-iap`.

Everything here runs against **your PC's local database**. Nothing touches staging or production, nothing sends a real
email or WhatsApp message, and the only Apple purchases are Sandbox ones.

## 0. What was prepared

| Where | What | Committed? |
|---|---|---|
| `mobile/package.json` | `expo-dev-client` added (needed for a development build; Expo Go cannot load `expo-iap`) | yes (EAS builds what is committed) |
| `mobile/.env.local` | `EXPO_PUBLIC_API_HOST=192.168.100.3` (your PC on Wi-Fi) | git-ignored |
| `backend/.env` | local keys added: app DB user, fresh JWT secret and OTP pepper, `PORT=3010`, `API_BIND=0.0.0.0`, `BRANCH_ENTITLEMENTS=enforce`, `APPLE_SEATS_ENABLED=1`, Apple Sandbox settings. Backup: `backend/.env.bak-before-device-test` | git-ignored |
| `backend/scripts/local-guard.ts` | refuses unless `APP_ENV` is unset/development and every DB URL is on this machine | new |
| `backend/scripts/local-verification-code.ts` | reads the signup code for one contact from the local dev outbox | new |
| `backend/scripts/local-billing-fixtures.ts` | makes seven `[TEST - simulated Apple]` businesses through the real purchase/refund/reversal code | new |

## 1. One-time setup

### 1.1 Database and API (PC)
1. Start WAMP (its MySQL service needs administrator rights, so I could not start it).
2. Apply migrations 0139–0143 and start the API:
   ```powershell
   cd "C:\wamp64\www\Dukan ERP\backend"
   ```
   ```powershell
   npx prisma migrate deploy
   ```
   ```powershell
   npm run start:dev
   ```
   Expect `API listening on 0.0.0.0:3010/api`.
3. Windows Firewall: when asked, allow Node.js on **Private** networks (ports 3010 for the API, 8081 for Metro).
4. From the iPhone's Safari, open `http://192.168.100.3:3010/api/health` — `"status":"ok"` means the
   phone reaches the PC. Both must be on the same Wi-Fi.

### 1.2 Genuine Sandbox purchases (optional) — every prerequisite
The seven fixture businesses (§4) use **simulated** Apple purchases and need none of this. A genuine Sandbox purchase
from the phone needs **all** of:

1. **App Store Connect → Business:** the Paid Apps Agreement active (tax and banking forms complete). Without it
   StoreKit returns no products.
2. **The 12 products** created as **non-renewing subscriptions** (docs/123 D1) with exactly these
   IDs, each with a price, at least one localization and a review screenshot, status at least *Ready to Submit*:
   `mr.tsxmr.dukanerp.store.<activity>.<1|3|12>m` for the three activities, and `mr.tsxmr.dukanerp.seat.<1|3|12>m`.
   New products can take a few hours to appear in Sandbox.
3. **The App ID** `mr.tsxmr.dukanerp` with the In-App Purchase capability, and the development build signed for that
   bundle ID (the EAS development profile uses it).
4. **A Sandbox tester** (App Store Connect → Users and Access → Sandbox), signed in on the iPhone under Settings →
   Developer → Sandbox Apple Account (that menu appears once Developer Mode is on, §1.3). Never your real Apple Account.
5. **Backend:** `APPLE_BUNDLE_ID=mr.tsxmr.dukanerp`, `APPLE_ENVIRONMENT=Sandbox` (both already in the local `.env`), and
   Apple's root certificate **Apple Root CA - G3** from `https://www.apple.com/certificateauthority/` saved as
   `backend/.apple-root-ca/AppleRootCA-G3.cer` (folder git-ignored), then restart the API. Without it, buying answers
   "purchases not configured". `APPLE_SEATS_ENABLED=1` for seats.
6. **Local limits:** the purchase is verified from the app's signed transaction, so granting works locally. Apple's
   **server notifications** (refunds, reversals) need a public HTTPS URL and never reach a PC — refunds are only tested
   through the fixtures here, or on staging.

### 1.3 The development build (EAS, because a Windows PC cannot build iOS)
1. Commit `mobile/package.json` + `package-lock.json` (the `expo-dev-client` addition).
2. Register the iPhone once — open the link it prints on the iPhone and install the profile:
   ```powershell
   cd "C:\wamp64\www\Dukan ERP\mobile"
   ```
   ```powershell
   npx eas-cli device:create
   ```
3. Build (signs in to your Apple Developer account when asked; ~15–25 min in the cloud):
   ```powershell
   npx eas-cli build --profile development --platform ios
   ```
4. Open the build link on the iPhone, install, then Settings → Privacy & Security → **Developer Mode** → on (restart).
5. Each test session, start Metro and scan the QR code with the iPhone camera:
   ```powershell
   npx expo start --dev-client
   ```
   The build only needs redoing if native code changes; JavaScript changes load live.

## 2. Signup and verification

Local development puts codes in the **dev outbox** instead of sending them. Read one with:
```powershell
cd "C:\wamp64\www\Dukan ERP\backend"; npx ts-node scripts/local-verification-code.ts <email-or-phone>
```

| # | Do | Expect |
|---|---|---|
| S-1 | Register with an **email** (`you+1@fixtures.dukan.test`) | Code screen; the helper prints the code; entering it lands in the new shop, on its trial |
| S-2 | Register with a **phone** (`+222 4x xx xx xx`) — the WhatsApp path | Same; the helper accepts the number as typed |
| S-3 | Enter a wrong code 3+ times | Attempts limit message; a new code can be requested |
| S-4 | Let a code expire, then use it | Refused; resend works |
| S-5 | Sign out, sign back in | Works with the password chosen |

Real email/WhatsApp delivery is **not** tested here — that needs staging with Brevo/WhatsApp configured.

## 3. Plans in English, French and Arabic

Switch language on the sign-in screen or in More → Appearance. Check each of §4's businesses in all three.

- Every string translated (no raw keys like `plans.end.split`), no English left in FR/AR.
- Arabic: right-to-left layout, dates readable, ranges in the right order, prices not mirrored wrongly.
- Dates are calendar dates (no ISO timestamps, no time zone noise).

## 4. Store and seat eligibility, dates, renewal, held seats, split coverage

Make the labelled businesses (after §1.1). The script lists them first; `--apply` asks for one password used by all:
```powershell
cd "C:\wamp64\www\Dukan ERP\backend"; npx ts-node scripts/local-billing-fixtures.ts
```
```powershell
npx ts-node scripts/local-billing-fixtures.ts --apply
```
Sign in as `<key>@fixtures.dukan.test`. All rows are Sandbox test rows; a rerun leaves existing ones alone.

| Sign in as | Business | Check on Plans |
|---|---|---|
| `t1-paid@fixtures.dukan.test` | [TEST - simulated Apple] 1 Paid 3 months | One paid range today → +3 months; seat offers for 1 and 3 months, 12 refused (needs renewal) |
| `t2-split@fixtures.dukan.test` | [TEST - simulated Apple] 2 Split coverage | **Three ranges**: Paid month 1 / Not paid month 2 (read-only) / Paid month 3 — never one "active until"; seats only inside month 1; purchase list shows month 2 refunded with removed days |
| `t3-reversed@fixtures.dukan.test` | [TEST - simulated Apple] 3 Refund reversed | One continuous range again; purchase list shows the refund and the **restored** dates |
| `t4-gap-today@fixtures.dukan.test` | [TEST - simulated Apple] 4 Inside a gap | Store **read-only now** (no grace), paid again from the date shown; selling refused, viewing allowed |
| `t5-ends-soon@fixtures.dukan.test` | [TEST - simulated Apple] 5 Renews soon | Ends in ~5 days; renewal reminder wording; renewing adds after the paid end |
| `t6-held-seat@fixtures.dukan.test` | [TEST - simulated Apple] 6 Held seat | A **held** 3-month seat: why it hasn't started, the paid end that would start it, its dates, and the refund note (Apple's form opens for the product's latest purchase — check the date Apple shows) |
| `t7-seat@fixtures.dukan.test` | [TEST - simulated Apple] 7 Active seat | One seat running with its own dates; store dates unchanged by it |

On a fresh signup from §2 (trial): no seat is offered; buying a store month is offered.

With §1.2 done, buy a store month with the Sandbox account on `t1-paid` → it is added **after** the paid end, once,
even if you tap Restore. Refunds/reversals from Apple cannot reach a PC, which is why §4 uses fixtures for them.

## 5. Existing shop features (regressions)

Use a §2 shop on trial and `t1-paid`:

- Add a product and stock (including an IMEI phone), edit, search; scan if you use it.
- Sell: basket, payment, receipt; view it in Sales and the period view.
- Partners/customers, money hub, agent reports/transactions where your shop type shows them.
- Repairs or any other screen you use daily.
- More → Settings, Appearance, notifications; sign out/in; a second user invitation.
- On `t4-in-gap`: confirm the read-only store blocks changes but still shows data.

Note anything that looks different from the current production app.

## 6. Not covered here
Real email/WhatsApp delivery, Apple's refund and reversal notifications, App Store review, the portal's web screen,
and staging. Remove the local keys afterwards by restoring `backend/.env.bak-before-device-test`.
