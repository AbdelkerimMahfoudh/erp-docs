# 132 — Staging for `apple-iap` on the production host (2026-12-11)

> **Removed 2026-12-12 (docs/93 O-A9).** Staging no longer exists; production is the only environment. What was done:
> - **Final copy:** the staging database dump, `/srv/erp-staging` (env, secrets, backups; not the source) and the
>   (empty) uploads volume were archived into one file, encrypted to production's backup age recipients:
>   `C:\Users\HP\.tsxmr\backups\erp-staging-final-20261212T113856Z.tar.age` (sha256 `77f56307…3c71`).
> - **Route:** `staging-api.caddy` moved out of `/srv/erp-production/web/enabled/` (kept as
>   `/home/tsxmr-admin/staging-api.caddy.removed`); production's edge restarted (live reload is off).
> - **Guard back on:** `ALLOW_SHARED_STAGING` removed from production's `stack.env` (copy:
>   `backups/stack.env.pre-staging-removal-20261212`), so production's scripts again refuse to run beside a staging stack.
> - **Deleted:** containers `erp-staging-api-1`/`-db-1`, volumes `erp-staging_db-data`/`_uploads`, networks
>   `erp-staging_edge`/`_internal`, images `erp-api(-tools):72075b1d…` and `mysql:8.4`, and `/srv/erp-staging`.
> - **DNS:** the Cloudflare A record `staging-api.tsxmr.com` was deleted the same day, and so were the browser-test
>   hosts `erp-test.tsxmr.com` and `dukan-test.tsxmr.com` (docs/102; their `/srv/erp-web` content no longer existed).
>   Their edge sites `test-app.caddy`/`test-console.caddy` were moved out of `web/enabled/` to
>   `/home/tsxmr-admin/*.caddy.removed`. The four `TEST_*` lines were removed from production's `stack.env`
>   (copy: `backups/stack.env.pre-test-sites-removal-20261212`); the compose file defaults them to empty.
> - **Not changed:** the Brevo key staging used is the one production now uses, so it stays. The `deploy/staging/` code stays in the
>   backend repo: production's smoke test runs `deploy/staging/smoke.mjs`.
>
> The rest of this document describes staging as it was.

Staging runs on the production server (tsxmr-app-01, 178.104.245.227) because no second server is funded. It shares only
the machine and production's edge (Caddy); its database, users, secrets, storage and hostname are its own. No secret is
in this document or in git.

## What is deployed

| | |
|---|---|
| URL | https://staging-api.tsxmr.com (Cloudflare A record, DNS only → 178.104.245.227) |
| Backend | branch `apple-iap`; image `erp-api:8abe2abad96e…` (later commits are deploy config and fixture scripts only) |
| Checkout | `/srv/erp-staging/erp-backend` (git bundle, like production) |
| Settings | `/srv/erp-staging/api.env` (600), `deploy/staging/stack.env` (git-ignored, `STAGING_SHARED_EDGE=1`) |
| Secrets | `/srv/erp-staging/secrets/` (700): DB passwords, `apple/SubscriptionKey_C499NX4Z8F.p8`, `apple/roots/AppleRootCA-G3.cer` + `G2` |
| Containers | `erp-staging-db-1` (mysql 8.4, 768 MB cap), `erp-staging-api-1` (512 MB cap); no staging edge |
| Database | `phonestore_staging`, 142 migrations; staging-only identities (16/16 identity checks passed) |
| Mobile | EAS profile `staging` → TestFlight internal group "Team (Expo)" only; build number 9 (first) |

Settings that matter: `APP_ENV=staging`, `BRANCH_ENTITLEMENTS=enforce`, `APPLE_ENVIRONMENT=Sandbox`, `APPLE_SEATS_ENABLED=1`,
`EMAIL_CHANNEL=smtp` (Brevo, rotated key 2026-12-11), `EMAIL_ALLOWED_RECIPIENTS` = the tester's own address only,
`STAGING_CONTACT_OUTBOX=enabled`, `PORTAL_ORIGIN=https://dukan-test.tsxmr.com`, `CORS_ORIGINS=` (none).

Apple: In-App Purchase key `C499NX4Z8F` (staging-server); App Store Server Notifications **Sandbox** URL
`https://staging-api.tsxmr.com/api/v1/billing/apple/notifications`, version 2. The Production notification URL was not
changed. App Store Connect API key `V69D5HCUM7` (eas-build, Admin) lives only in the owner's `~/.tsxmr/`.

## How it touches production (three approved steps)

1. `/srv/erp-production/web/enabled/staging-api.caddy` (copy of `deploy/staging/shared-edge/staging-api.caddy`).
2. The staging API joins `erp-production_edge` with the **single** alias `erp-staging-api` (`staging_connect_production_edge`
   in `deploy/staging/lib.sh`; never through Compose — see the incident).
3. Production's edge restarted once (2026-12-11 ~11:40 UTC, ~1.4 s). All five production hosts answered as before.

### Incident, 2026-12-11 ~11:33–11:38 UTC

Compose put the staging API on production's edge network under its service name `api` too — the name production's Caddy
proxies to. For about four minutes `api` could resolve to either container, so some production API requests may have
been served by staging. All data is test data. Fixed by reconnecting with one alias; `deploy.sh` now refuses if `api`
reappears (commit `a38b09b`). Check any time: `docker exec erp-production-edge-1 getent hosts api` → only production's IP.

## Checks run

- Smoke: 14/14 against https://staging-api.tsxmr.com (TLS, redirect, health, readiness = staging, commit, closed docs,
  auth, no stack traces, headers, rate limits, CORS, webhooks).
- Production after every change: `api.tsxmr.com` health 200, readiness `environment: production` (6/6 samples).
- Apple: preflight "Sandbox · 5/5 settings · seats on sale"; ApplePurchaseModule loaded. Unsigned POST to notifications:
  staging 400 (route present, refuses), production 404 (no Apple code at all → production cannot accept any Apple
  transaction; production stays `BRANCH_ENTITLEMENTS=shadow`).
- Brevo: SMTP AUTH succeeded with the rotated key. A recipient off the allowlist is refused before Brevo (unit tests).
- Backup before any of this: `phonestore-20261211T102346Z.sql.gz.age`, restore drill matched all 144 tables / 6219 rows.

## Test businesses — SIMULATED Apple purchases

Made by `scripts/staging-billing-fixtures.ts` (staging-only guard). Purchases go through the real services but skip
Apple's signature: they are NOT real Sandbox purchases. Sign in with `<key>@staging.fixtures.dukan.test` and the fixture
password from the git-ignored `backend/.env.fixtures`.

t1-paid · t2-split · t3-reversed · t4-gap-today · t5-ends-soon · t6-held-seat · t7-seat (expectations: docs/131).
Two half-made attempts are renamed "[RETIRED TEST] 1 Paid 3 months (…)"; nothing was deleted.

Real Sandbox purchases are only those made in the TestFlight build with a Sandbox Apple account.

## Redeploy

```
cd /srv/erp-staging/erp-backend && git pull --ff-only ~/erp-backend-<commit>.bundle apple-iap && deploy/staging/deploy.sh
```

## Shut staging down / roll back

1. Take it off the internet: `sudo rm /srv/erp-production/web/enabled/staging-api.caddy && docker restart erp-production-edge-1`
   (a ~2 s production blip), then check the five production hosts.
2. `docker network disconnect erp-production_edge erp-staging-api-1`
3. Stop: `cd /srv/erp-staging/erp-backend && source deploy/staging/lib.sh && compose down` (data volume kept;
   `compose down -v` deletes the staging database).
4. Remove the Cloudflare `staging-api` record; set the Sandbox notification URL in App Store Connect to empty; revoke the
   In-App Purchase key `C499NX4Z8F` and the API key `V69D5HCUM7` if no longer needed.
5. Previous staging image: `deploy/staging/rollback.sh` (targets in `/srv/erp-staging/backups/deployments.log`).

Production restore, should it ever be needed: the encrypted backup above, key in the owner's `~/.tsxmr/`.
