# The Cloudflare backend (D1 + R2)

The backend replaced Google Forms, the Google Sheet and the Sheet script (ADR-25 and ADR-27). **We built and tested it. The tests are 73 unit tests and 178 browser tests. They run against the real code on an in-memory SQLite database. The backend went live on 2026-10-30.** [cutover.md](cutover.md) describes how we switched it on. [handoff.md](handoff.md) describes the state.

All backend code is in `worker/` and in one Pages Function, `functions/api/[[path]].ts`. The Function only connects the bindings to `handle()` in `worker/src/handler.ts`.

The site side is `src/app/[lang]/account/` (sign-in, profile and games) and `src/components/account/`. The admin page signs in in the same way and calls `/api/admin`.

## Data (D1)

The schema starts in `worker/migrations/0001_init.sql`.

- One verified email is one **account**.
- An account has at most one **profile** (the GM) and any number of **games**.
- Other tables: `admins`, `activity` (the audit trail), `login_tokens`, `sessions` (hashes of the tokens only), `rate_events` (limits) and `meta` (build state).
- Pictures are R2 objects (`covers/…` and `photos/…`). A key refers to each one.

## How the backend meets the rules

| Rule | Where |
|---|---|
| One account for each verified email. `a.b+x@gmail.com` is `ab@gmail.com`. | `normalizeEmail`, `accounts.email UNIQUE` |
| One profile for each account and many games. All of them belong to the account of the session. | `profiles.account_id UNIQUE`, `store.ts` |
| The same WhatsApp number on two profiles goes to the admin as a flag. | `sharesPhoneWith` in the queue, `check.duplicatePhone` |
| An admin asks to merge a duplicate into the real account. The owner of that account accepts while signed in. Then the games move and the email still signs in (ADR-45). | `merge` action → `merge_requests`, `POST /merge/respond`, `accounts.merged_into` |
| Only Jabodetabek and online. The short description has at most 80 characters. | `worker/src/rules.ts`, `src/lib/areas.ts` (enforced, not only a warning) |
| A GM marks a game full or erases it without a review. | `POST /games/:id/full`, `DELETE /games/:id` |
| Any other change goes back to review, as before. | `saveProfile`, `saveGame` |
| A person can erase their account and pictures. | `DELETE /api/account` |

## API (`/api/*`, same origin as the site)

| Call | Who | What it does |
|---|---|---|
| `POST /login/request {email, turnstile}` | anyone | Emails a one-time link (15 minutes). It always answers ok for a well-formed address. The limit is 5 for each address and 20 for each IP in one hour. |
| `POST /login/verify {token}` | anyone | Opens the link one time. Sets the `tpk_session` cookie (HttpOnly, Secure, SameSite=Lax, 30 days). |
| `POST /logout`, `GET /me` | signed in | Ends the session. Returns the account, its profile and its games. |
| `PUT /profile`, `POST /games`, `PUT /games/:id` | signed in | Create or change. Invalid input gets the answer 422 with `fields`. A game must answer the content warnings (written, or `noWarnings`) and the safety tools (`safetyKeys` or `safetyTools` text). `sessionHours`, `characters` and `needs` are optional (ADR-49). `onDemand` needs no date. `cities` gives one or more places for an in-person game. A game can have up to five `genres` (ADR-52). |
| `POST /games/:id/full {full}`, `DELETE /games/:id`, `DELETE /account` | the owner | Self-service. |
| `POST /games/:id/extend` | the owner, games on request only | Keeps the listing 30 days longer (from today if it ran out). Answers `{expiresAt}`. Answers 404 for a dated game (ADR-52). |
| `POST /merge/respond {id, accept}` | the owner of the account that the request names | Accepts or declines the merge request of an admin. `GET /me` lists the requests as `mergeOffers`. Anyone else gets 404. |
| `POST /images?kind=cover\|photo` | signed in | WebP, JPEG or PNG, read from the bytes. A cover can have up to 1.5 MB. A photo can have up to 600 KB. |
| `GET /live` | anyone | The public data (no phone numbers). The edge caches it for about 20 s. The games list, the game pages and the Game Master pages show it between builds. |
| `POST /contact {gm}` | anyone, from the site | The phone number of one live Game Master, for a tap on WhatsApp. The limit is 30 an hour for each address and 600 an hour in total. |
| `POST /report {kind, id, reason}` | anyone, from the site | Reports a live game or profile. The limit is 6 an hour for each address. The third different reporter holds the listing. |
| `GET /img/<key>` | anyone | Gives only the pictures of live items (cached without an end date). The build key and admins see all pictures. |
| `POST /admin {action, …}` | admins | `whoami`, `queue`, `review`, `patch`, `admin.add`, `admin.remove`, `merge`, `deploy` (the names of the old script). |
| `GET /public`, `GET /health` (both with `Authorization: Bearer <build key>`) | the build, the owner | `/public` gives the public data. `/health` gives counts, `lastBackupAt`, `backupError`, `lastMailOkAt` and `lastMailError` (no personal data). |

Every write needs the `Origin` of the site and JSON. D1 holds the rate limits for sign-in, uploads, phone numbers and reports.

The backend combines deploys. An ordinary change starts at most one build in 2 hours. A listing that just went live starts one build in 10 minutes (at most 12 a day). One forced build a day (`daily`) also runs.

## More calls in the API

| Call | Who | What it does |
|---|---|---|
| `POST /cron?job=tick\|daily` (with the same header) | the timers (the Worker in `cron/`) | `tick` sends a waiting build. `daily` backs up to R2 (JSON of every table, and games and profiles as CSV, kept 14 days), tidies the sign-ins and rebuilds. |

## What the tests cover

- `tests/unit/worker.test.ts` tests the API through its HTTP handler. It covers accounts, limits, review, self-service, pictures, builds, backups and timers.
- `tests/e2e/{account,admin}.spec.ts` tests the real built pages against the real backend. `tests/support/test-server.ts` gives each test its own database, bucket, mailbox and clock.

## Request budget (ADR-46)

The free plan of Cloudflare allows 50 database queries for each request ([limits](https://developers.cloudflare.com/d1/platform/limits)).

A review call decides at most `REVIEW_MAX_IDS` (5) records. It makes one read and one `db.batch` of every change and its log row. Then it sends the emails. The admin page sends longer selections in turns.

To erase an account, the backend makes three reads and one batch. The number of games of the person does not change this.

`tests/unit/worker.test.ts` counts the statements of these calls. It counts each statement of a batch on its own, which is the worst case. The test fails above 50.

The daily job erases at most 1 account or warns at most 3 accounts. It never does both in one run. The reason is the same limit. A unit test counts the statements of daily runs that do each of these, with a game on every account. An erase uses about 19 of the 50. The rest of the job uses about 27.

## What the tests do not prove

The tests use SQLite and an in-memory bucket. These sit behind the same `Db` and `Bucket` interfaces as D1 and R2. Only the cutover checks in [handoff.md](handoff.md) used the live database, the live bucket, the mail relay and Turnstile.

If production behaves differently, look first at the thin connection code: `functions/api/[[path]].ts`, `worker/src/email.ts` and `verifyTurnstile`.

## Self-monitoring and expiry of unused accounts (ADR-27)

- **Mail:** Each send goes through `recordingMailer` (`worker/src/email.ts`). It keeps the last success and the last error in `meta`. `/api/health` shows them. The error is the code of the relay (`mail_failed_quota`, `mail_failed_unauthorized` and others). It never contains an address.
- **Backups:** The daily job records `backup_ok_at` or `backup_error`. If it fails, the job emails the owner, runs the rest and makes the timer call fail. The 10-minute tick (`watchBackup`, `worker/src/watch.ts`) emails the owner one time a day while no backup succeeded in the last 36 hours.
  - The JSON holds every table in `TABLES` (`worker/src/backup.ts`). `NOT_BACKED_UP` names the other tables and gives the reason.
  - `restoreSql` turns a backup into SQL for an empty database (`npm run restore:sql`, docs/runbook.md). A unit test restores a full backup and compares every table (ADR-55).
- **Retention** (`worker/src/retention.ts`, run by the daily job): The job emails an account that has no sign-in for 730 days. If nobody uses the account in the next 30 days, the job erases the account with its profile, games and pictures. A sign-in cancels this (`last_seen_at` and `expiry_warned_at` in `0002_retention.sql`). Admins and the owner never expire. Each run erases at most 1 account or warns at most 3 accounts. It never does both (`ERASE_PER_RUN` and `WARN_PER_RUN` in `worker/src/retention.ts`).
