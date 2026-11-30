# Runbook

This runbook tells you what to do when something needs action or when something breaks.

- [cutover.md](cutover.md) explains how to go live from nothing.
- [architecture.md](architecture.md) explains how the parts fit together.
- [backend.md](backend.md) describes the API and the data.
- [../DECISIONS.md](../DECISIONS.md) gives the reasons for the design.

## The parts and where each one lives

| Part | Where | You open it to |
|---|---|---|
| The website and `/api` | https://quest-board-tpk.pages.dev. Cloudflare Pages builds it from the `main` branch of the GitHub repo. | See what players see. Read a build log, retry or roll back. |
| The admin page | `/en/admin/` on the site | Release or hide held, reported or live listings. Add admins, merge profiles and publish now. |
| The database | Cloudflare → Storage & databases → D1 → `quest-board` | Read or fix rows. Decide on the admin page, not here. |
| Pictures and backups | Cloudflare → R2 → `quest-board-images` (`covers/`, `photos/`, `backups/`) | Download a backup. |
| The timers | Cloudflare → Workers & Pages → `quest-board-cron` | Read its logs and its error count. |
| The mail relay | The Apps Script project (`apps-script/Code.gs`) at script.google.com | Read **Executions** when email stops. |
| A look inside | `GET /api/health` with `Authorization: Bearer <build key>` | See counts, the last backup and the last mail success and failure. |

Everything runs on free plans.

## How a change reaches the site

A change is on the site within about a minute. The pages read `/api/live`, which the edge caches for 20 seconds. Nobody must press a button.

The static copy is what search engines and link previews read. The backend rebuilds it later:

- For an ordinary change, the backend asks Pages to rebuild at most one time in 2 hours.
- When a listing just went live, the backend asks within 10 minutes (at most 12 times a day). This makes the page of the listing exist.
- The one-minute tick sends a waiting build.
- The Worker forces one build a day, so ended listings leave.

The free plan of Cloudflare allows 500 builds a month. These gaps give about 390 builds at the most.

A change stays marked "waiting" until the site shows that a build included it. Each build writes `/build.json` with the time that it read its data. The one-minute tick compares that time with the change.

A build can fail to land. The build can be refused, can fail, or can go over the monthly limit. Then the backend sends it again after 10, 20, 40 and 60 minutes. After three sends, the owner gets an email and `/api/health` shows `deploy.failingSince` (ADR-46).

The build key and the other secrets are in two places. One is `.cloudflare.local.json` (git-ignored, on the computer of the owner). The other is the encrypted variables of the Pages project. You can recover from the loss of the file. Run `npm run cloudflare:setup` to make a new key and set it on the project. Then run `npm run cron:deploy` to set it on the Worker.

## Everyday jobs

| Job | How |
|---|---|
| Release or hide a listing | Open `/en/admin/` → Held (scam wording or 3 reports) or Live → open the listing → Release, or Hide with the reasons. The GM gets an email in both languages. The games of a held Game Master stay off the site until you release the Game Master. |
| Put a change live now | Admin page → **Publish now** |
| Add an admin | Admin page → Admins → Add admin. Enter the email address. The new admin signs in with an emailed link. |
| Delete an admin | Admin page → Admins → `Remove`. Only the owner can do this. |
| Feature a game | Admin page → open an approved game → Feature |
| Merge two profiles of one person | Admin page → open the profile that must go → *Ask to merge into…*. The person who receives the merge accepts on their account page. The request lapses after 7 days. |
| Read what happened | D1 console: `SELECT * FROM activity ORDER BY id DESC LIMIT 50` |

## Change the code

Commit to `main` and push. GitHub CI runs these checks: the audit, typecheck, lint, unit tests, the demo and empty builds, and the browser tests in three browsers. Cloudflare builds and deploys the site and `/api` from the same push. Do not merge on red.

- **A schema change** is a new file in `worker/migrations/`. Apply it to the live database **before** you push the code that uses it. `npm run cloudflare:setup` applies the migrations that the database does not have yet. Add the new file to the list in `scripts/cloudflare-setup.mjs`.
- **The mail relay** (`apps-script/Code.gs`): A push does not deploy it. Run `npm run script:deploy`. This needs `clasp` (see the top of `scripts/push-apps-script.mjs`). The login lives in `.clasprc.json` in your user folder. To end it, run `npx @google/clasp@3.4.1 logout`. Then revoke it at https://myaccount.google.com/permissions.
- **The timers Worker** (`cron/`): Run `npm run cron:deploy`.

## Roll back

- **The site and `/api`:** Open Cloudflare → the project → Deployments. Select an earlier successful production deployment. Select Rollback to this deployment. Alternatively, revert the commit on `main` and push. The build reads the data at build time. A rollback therefore serves old pages with old data.
- **The database:** A deployment does not roll back the database. A migration only adds columns, so older code keeps working with it.

## When something breaks

### A build failed

You get an email from Cloudflare. The admin page says *the last publish is not in this page yet*. The live site stays up as it was. Open Cloudflare → Deployments → the failed deployment → its log.

| The log says | Cause and fix |
|---|---|
| `The backend answered 403` or `did not answer with JSON` | `TPK_BUILD_KEY` and `BUILD_KEY` differ. Run `npm run cloudflare:setup`. It sets both from `.cloudflare.local.json`. Then retry. |
| `The backend answered 5xx` | The backend is down or the database binding is missing. Check `GET /api/health` (build key header). Check Pages → Settings → Bindings (`DB`, `IMAGES`). |
| `[data] warning:` lines | A record was unusable, so the build dropped it. The build kept the good records. Read the line. It names the game or the Game Master. Ask the GM to fix the record. |
| `could not download the cover` | The picture is missing from R2. The card shows a color. Ask the GM to upload the picture again. |
| Something about `npm` or `node` | Cloudflare uses `NODE_VERSION` = 24. Check that variable. |

To retry, open Deployments → the failed deployment → Retry deployment. A build with bad data fails on purpose. This stops the site from publishing bad data.

### Nobody can sign in (no email arrives)

1. Call `GET /api/health` (build key header). `lastMailError` tells you why the last send failed.
   - `mail_failed_quota` means the daily limit of Gmail. It clears the next day.
   - `mail_failed_unauthorized` means that the secret in the Apps Script and `MAIL_SECRET` differ. Run `npm run script:deploy`, then `npm run cloudflare:setup`.
   - Open the Apps Script **Executions** page for the own error of Google.
2. Check Turnstile. If it is on and the button on `/en/account/` never becomes solid, the browser blocks the widget. Check the browser console. To switch Turnstile off, delete `TURNSTILE_SECRET` and `NEXT_PUBLIC_TURNSTILE_SITE_KEY` from the Pages variables and rebuild. The rate limits stay.
3. The owner can always sign in with `OWNER_EMAIL`. If that variable is wrong, nobody is an admin.

### The owner got "no backup for N hours" or "the daily backup failed"

The tick sends this email at most one time a day. Open the Worker `quest-board-cron` → Logs. A failing `daily` run shows the error. These are the common causes:

- Somebody deleted the Worker, or its `BUILD_KEY` secret no longer matches. Run `npm run cron:deploy`.
- R2 is over its free limit or is off.
- The site was down at 01:30 Jakarta time.

To test, run the job by hand: `POST /api/cron?job=daily` with the header `Authorization: Bearer <build key>` and an `Origin` header of the site. Then `GET /api/health` (build key header) shows `lastBackupAt` and `backupError`.

### A status changed and nobody knows why

Open the D1 console and run `SELECT * FROM activity ORDER BY id DESC LIMIT 100`. One row records each event. The events are a decision, a change of a GM, a new or deleted admin, a merge, a deletion and an expiry. A row shows when it happened, what happened, which listing and who did it. The who is the email of an admin, or *the daily job*. A change with no matching row happened by hand in the D1 console.

### A listing must come down now

1. Open the admin page. Reject the listing. For a Game Master profile, use the Game Masters tab. Then press **Publish now**.
2. Within a few minutes, the lists, the sitemap and the data no longer have the listing. Its own address shows *no longer listed* with no details and no contact. The cover images of deleted games can stay in caches ([ADR-11](../DECISIONS.md)).
3. If the listing is a scam, keep the row. It records the reason.

### Somebody exposed the build key or the deploy hook

- **Build key:** Delete `buildKey` from `.cloudflare.local.json`. Run `npm run cloudflare:setup`, then `npm run cron:deploy`. Retry the deployment. The project and the Worker both get the new key.
- **Deploy hook:** Open Cloudflare → the project → Settings → Builds → Deploy hooks. Delete the hook named `backend`. Delete `deployHook` from `.cloudflare.local.json` and run `npm run cloudflare:setup`. The script makes a new hook and sets it.

### A damaged or deleted database

There are two ways back. Both replace the data that exists now. Decide first which moment to go back to. Expect to lose the changes after that moment.

**A mistake in the last 7 days:** Somebody deleted or changed rows by accident, or a migration was bad. Cloudflare keeps a history of the database. This is D1 Time Travel. The free plan keeps 7 days and the paid plan keeps 30. Time Travel puts the whole database back to one moment, in place.

1. Run `npx --yes wrangler@4.156.2 d1 time-travel info quest-board --timestamp="2026-11-06T10:00:00+07:00"`. It shows that you can reach the moment.
2. Run `npx --yes wrangler@4.156.2 d1 time-travel restore quest-board --timestamp=<the same moment as Unix seconds>`. Wrangler prints a bookmark of the state that it replaced. Keep the bookmark. It undoes the restore (`--bookmark=<it>`).
3. Ask for a build with the **Publish now** button of the admin page. The static pages then match.

**The database is gone, or the damage is older than 7 days:** use the nightly backup.

Each night the Worker copies the tables to R2 as `backups/<date>.json`. The tables are accounts, profiles, games, admins, activity, merge requests and reports. The Worker also writes the games and the profiles as CSV, which you can open in a spreadsheet. R2 keeps the newest 14 days.

The backup leaves out some data on purpose: sign-in links, sessions, rate limits and the own state of the backend. People sign in again and the rest starts new. `NOT_BACKED_UP` in `worker/src/backup.ts` lists them. A unit test fails if a new table is in neither list.

1. Open Cloudflare → R2 → `quest-board-images` → `backups/`. Download the newest `<date>.json`.
2. Run `npm run restore:sql -- <folder>/<date>.json`. The command writes `<date>.restore.sql` next to the file. It prints how many rows each table has. Make sure that the numbers look right.
3. If the database still exists but its damage is older than 7 days, delete it first (Cloudflare → D1 → `quest-board` → Settings → Delete). Download the backups before this step. Deleting the database does not touch R2, but download them anyway.
4. Run `npm run cloudflare:setup -- --backend-only`. It makes an empty `quest-board` database, applies every migration and binds the site to it. The build then uses the empty day-one data. It does not ask the backend, which has no restored data yet.
5. A changed binding reaches the site only with a new deployment. Open Cloudflare → the project → Deployments → **Retry deployment** (or push). Wait until `GET /api/health` (build key in an Authorization header) answers. **Do not sign in and do not open the admin page before step 6.** A new account for your address would make the load fail on its unique email.
6. Run `npx --yes wrangler@4.156.2 d1 execute quest-board --remote --file <folder>/<date>.restore.sql`. It loads the rows in one transaction. All rows load or none load. The database checks references at the end.
7. Handle the people who deleted their account after the backup (see below). Then run `npm run cloudflare:setup` again without the flag. Press **Retry deployment** one more time. The build now reads the restored data. Sign in and press **Publish now**. Open a few games and Game Masters to check them.
8. Delete the downloaded `.json` and `.restore.sql` files. They hold personal data. The timers Worker does not use the database, so it needs nothing.

**A restore brings back everyone who deleted their account after the backup.** The backup still holds their email, WhatsApp number, bio and games. The deletion left no trace in the backup. Find these people before the site goes public again:

- Look in every backup that is newer than the one that you loaded. R2 keeps them 14 days. The `activity` rows of kind `erased` (the person asked) or `expired` (two years unused) name the account id in `subject_id`.
- The old database has the same rows if it still exists.
- Delete those accounts again. Each person can also sign in with their address and use `Erase my account`.
- If no newer backup and no old database exists, the only list is the people who asked. Tell them to do it again.

Never publish the restored data before you finish this work.

The restore has a test. `tests/unit/worker.test.ts` takes a nightly backup of a database that has every kind of row (a merged account too). It loads the SQL into a fresh database and compares every table.

The backups sit in the same Cloudflare account as the database. For this reason the owner keeps a copy outside Cloudflare on their own computer:

- `npm run backup:pull` (`scripts/pull-backup.mjs`) does this. It needs `wrangler` with a signed-in session.
- The command downloads the newest backup to `../quest-board-backups`. This folder is next to the project and never inside it, because the repository is public. You can name a different folder.
- The command deletes copies that are older than 28 days, like the bucket.
- Run it by hand now and then. Alternatively, let Windows run it each week. We did not set this up. One way, in PowerShell:
  `schtasks /Create /SC WEEKLY /D SUN /ST 09:00 /TN QuestBoardBackupPull /TR "cmd /c cd /d D:\TTRPG\Quest Board TPK && node scripts\pull-backup.mjs"`
- To delete the task, run `schtasks /Delete /TN QuestBoardBackupPull /F`.
- The copy holds names, emails and phone numbers. Keep the folder private.
- A person who deleted their account stays in a copy for up to 28 days. The backups of the site keep them for 14 days.

### Mail is over the limit

Apps Script allows about 100 emails a day on a free Gmail account. The relay stops at 90. The backend splits these 90 emails by kind. Each kind has a rolling window of 24 hours. One kind can never use the share of another kind (`MAIL_BUDGET` in `worker/src/email.ts`, ADR-47).

| Kind | Emails a day | What it is |
|---|---|---|
| sign-in | 40 | The one-time links. The backend counts them when someone asks for the link, so the visitor gets the message to try later. |
| decision | 20 | Approved, not approved and merge requests. If one does not go out, the backend reports it to the admin ("N decision email(s) could not be sent"). |
| notice | 20 | The review digest to the owner and each admin. The "still running?" warning to a Game Master whose game on request is about to run out (at most 5 a minute). |
| system | 10 | Backup, publishing and expiry warnings to the owner or to an inactive account. |

`GET /api/health` shows `lastMailError`. The value `mail_budget_<kind>` there means that this kind used its share. If the board grows past 90 a day, move `worker/src/email.ts` to a sending service on a domain of the community's own. This is one file. See "Mail deliverability" below.

### Mail deliverability: test it before the first invitation

The emails leave through a personal Gmail. Gmail to Gmail is usually fine. We did not prove other inboxes.

Before you invite Game Masters, do these steps:

1. Request a sign-in link to a test inbox at each of Gmail, Outlook and Yahoo. Add one on a company domain if you have it.
2. For each inbox, write down where the email went (inbox, spam or missing) and how long it took.
3. Put the result in `docs/handoff.md`.

If any email lands in spam, ask the owner of that inbox to mark it "not spam" one time. Plan the move to a sending service on a domain of your own (about 10 USD a year) with SPF, DKIM and DMARC. The swap changes only `worker/src/email.ts`. Until then, do these actions:

- Set a **Reply-To**. Add `"mailReplyTo": "<a mailbox people read>"` to `.cloudflare.local.json`. Run `npm run cloudflare:setup` (it sets `MAIL_REPLY_TO`). Run `npm run script:deploy` (the relay script passes it on). Without it, a reply goes to the personal Gmail that sends the email.
- A burst of bounces or spam reports against the personal account can cause Google to suspend Gmail. This takes the own email of the owner with it. Keep the daily volume low. Keep the hint "check your spam folder" on the sign-in page.

### The whole site is down

The site is static files on Cloudflare. Check https://www.cloudflarestatus.com first. A visitor needs only the static files. Only sign-in, the account pages, the admin page and builds need `/api`.

## What watches the system

| What | It tells you |
|---|---|
| Cloudflare notification *Project updates → Deployment failed* | A build failed (email). |
| The text *last publish is not in this page yet* on the admin page | A publish did not reach the site. |
| An email "no backup for N hours" or "the daily backup failed" | The timer or the backup is broken (at most one email a day). |
| The error count of the Worker `quest-board-cron` in the dashboard | A tick or a daily call failed. |
| `GET /api/health` with `Authorization: Bearer <build key>` | Counts, `lastBackupAt`, `backupError`, `lastMailOkAt` and `lastMailError` (no personal data). |
| The GitHub *Uptime* workflow (every 15 minutes at :07, :22, :37 and :52, `.github/workflows/uptime.yml`) | The home page, or the backend and the database, stopped answering. A failed run emails the owner of the repository. It is best effort, so an outage under about 15 minutes can pass unseen. GitHub switches a schedule off after 60 days without repository activity. If that happens, enable it again under Actions. |
| An email "the site is not getting its changes" (at most one a day) and `deploy.failingSince` in `/api/health` | A change waited for half an hour or more. The build can be refused, can fail or can not start. Read the newest deployment log. The tick keeps sending the build again. |
| The GitHub *Uptime* workflow, step "The site is not stale" | `/build.json` is more than 36 hours old. Publishing is stuck although every page answers. The daily build guarantees one build at least every 24 hours. |
| A review digest by email ("To review: N waiting") to the owner and each admin | Submissions wait for review. The site sends it when a burst settles (10 minutes), at most every 3 hours. It sends it again (once a day) when an item waited 3 days. There is no email for a single save. |
| GitHub CI on every push | The code breaks something. |
| Dependabot (every week) | Outdated dependencies. It ignores its eslint major version on purpose. |

If the mail itself is what broke, the alert email cannot go out. Look at `/api/health` now and then. Look at it also after any report of a missing email.

## Limits to know

- Only a request with the build key gets the public data and the pictures. The API address itself is public.
- Free-plan limits:
  - Pages allows 500 builds a month.
  - D1 and R2 are far above the size of this site. 10 GB of pictures is thousands of listings.
  - The one-minute tick of the Worker makes 1,440 calls a day, plus a few for each change. The limit is 100,000.
- The daily job warns an account that nobody used for two years. It deletes the account 30 days later. Admins and the owner never expire.
- The daily job warns at most 3 accounts or deletes at most 1 account in a run. It never does both. `ERASE_PER_RUN` and `WARN_PER_RUN` in `worker/src/retention.ts` set these numbers. They fit the 50 queries that a request can make.
