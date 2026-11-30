# Security audit of 2026-11-03

We made this audit with the Cloudflare security-audit skill (deep profile). The full run is outside the repository at `~/security-audit-skill/quest-board-tpk/run-1/`. It holds the ledger, the verified records with traces and the validators. This page is the report of that run.

**Profile:** deep.

**Scope:** worker/, functions/, cron/, apps-script/, src/, scripts/, tests/support/, public/_headers, .github/ and package.json.

**Source ref:** commit fdfd8d7 (clean worktree).

**Budget:** none set. The run used 61 agent invocations. These were 4 reconnaissance agents, 11 hunters in three waves, 4 coverage critics, 22 candidate verifiers and 20 final-record verifiers.

**Execution policy:** sandboxed-source-and-local-only. This Windows host cannot enforce an OS sandbox. Because of this, the run executed no target code. Every check is a source check.

**Prior runs:** none. The run reused no earlier records from the same source.

**This run is complete** (`run_status: complete`):

- The last two coverage critics accepted no further work. One was a post-wave critic. The other was a separate final-clean critic.
- Fresh agents verified every `needs_validation` record two times. These agents did not hunt the record. The first check was Phase 3. The second was Phase 5 against the audited commit.
- The run rejected the one candidate of the last wave.

The run has a limit. Source reading is the only evidence. The run executed nothing, so no record is `confirmed`.

## Security posture

The design is sound where it matters:

- The backend stores tokens and sessions as hashes.
- Sign-in links work one time.
- Every SQL statement uses parameters.
- Every GM write belongs to the profile of the session.
- The backend reads image types from the bytes.
- The public data has no emails.
- The build key and the relay secret fail closed.

The findings are gaps in four areas: lifecycle, roles, abuse limits and mail quota. They concern admin merges, delete and retention, the rate limiter and the mail quota.

Nothing could run, so the run marks no finding `confirmed`. All 20 findings are `needs_validation`. The run rejected 1 candidate (build-data-demo-fallback-on-production). Each finding has a trace that the source proves. Each finding also has the exact in-memory test that settles it. The regression tests that we wrote during the fixes are those tests.

## Findings with execution proof

None. The run could not execute code (see above).

## Needs validation (20)

The findings have no severity. Each has the same blocker: the run did not permit target execution. NEEDS-VALIDATION.md adds one deployment fact for each finding.

| Title | Fingerprint | Fix status |
|---|---|---|
| A unit-test fixture holds the live Apps Script id and deployment id (the mail relay URL). The docs call the repository public. | `apps-script.relay-ids-committed-in-test-fixture` | Fixed |
| The E2E test server binds all interfaces. It exposes endpoints for arbitrary SQL without authentication (/__test/sql, /__test/exec). They can create files on the developer machine. | `tests.test-server.unauthenticated-sql-on-all-interfaces` | Fixed |
| A merge of profiles lets an ordinary admin keep owner-level access after deletion, or lock the owner out. | `worker.admin.merge-ignores-owner-and-admin-roles` | Fixed |
| A profile merge sends the sign-in of one email into another account without proof of control. A GM can type a WhatsApp number and then take over the account of another GM or of an admin. | `worker.admin.merge-redirects-signin-without-proof` | Fixed |
| The admin queue response and its memory grow quadratically with the number of profiles that share one WhatsApp number. | `worker.admin.queue-shared-phone-quadratic-fanout` | Fixed |
| Any admin can delete any other admin who is not the owner. The code comment and the runbook say that only the owner can. | `worker.admin.remove-admin-not-owner-only` | Fixed |
| An admin approval flips a status by id. It applies to what the Game Master saved after the admin loaded the view. | `worker.admin.review-approval-not-bound-to-reviewed-version` | Fixed |
| Anonymous sign-in requests can use the 90 mails a day of the relay budget. Sign-in, decision mails, expiry warnings and owner alerts all share it. | `worker.auth.login-mail-shared-quota-exhaustion` | Mitigated |
| The limits for sign-in requests count against the target address. An anonymous caller can use the 5-an-hour link budget of a chosen address. This also works when the IP window of the caller is full and the backend sends nothing. | `worker.auth.login-rate-limit-email-slot-burn` | Fixed |
| The emailed sign-in token has no link to the browser that requested it. A pre-made link can cause login CSRF or session replacement. | `worker.auth.magic-link-not-bound-to-requesting-browser` | Fixed |
| Sign-in follows merged_into for one hop only. After a chained merge, the first mailbox lands on a dead account that a merge deleted. | `worker.auth.merge-chain-single-hop-login` | Fixed |
| Uploaded pictures that no row refers to survive the deletion of an account. Nothing reclaims them. | `worker.images.unreferenced-uploads-outlive-erase-and-accumulate` | Fixed |
| Each anonymous GET /api/img/<any key> scans the profiles and approved games with no index. | `worker.img.anonymous-lookup-full-table-scan` | Fixed (migration) |
| list() deletes duplicates from the whole submitted array or CSV with indexOf (O(n^2)) before it applies its maximum. It runs before the submit rate limit. | `worker.rules.list-quadratic-dedupe-before-cap` | Fixed |
| The delete of an account (self-service and two-year expiry) fails half-way for an account when an admin merged a duplicate into it. | `worker.store.erase-blocked-by-merged-into-fk` | Fixed |
| Delete and expiry leave the email and the name of the person in the activity log, which nothing prunes, and in the daily backups. They also leave replaced pictures in R2. | `worker.store.erase-leaves-activity-pii-and-superseded-pictures` | Fixed (live data) |
| GET /me gives the private admin note and the email of the reviewing admin to the Game Master. | `worker.store.me-exposes-admin-note-and-reviewer` | Fixed |
| POST /games/<id>/full has no rate limit. One Game Master can force a site rebuild every 30 s and grow the activity table without a limit. | `worker.store.setfull-unthrottled-build-and-log-amplification` | Fixed |
| There is no limit on games for each account and no admin delete. One account can grow games and activity until whole-table reads use all Worker memory or time. Those reads are buildPublic, the admin queue and the daily backup. | `worker.store.unbounded-game-rows-feed-whole-table-reads` | Partly fixed |
| The sliding-window limiter of D1 checks and inserts in separate statements. Concurrent requests can all pass. | `worker.util.allow-nonatomic-check-then-insert` | Fixed |

## Implementation status (added after the audit, with no change to a verdict)

- `apps-script.relay-ids-committed-in-test-fixture` (Fixed): The fixture uses made-up ids. A test fails if a tracked file holds an Apps Script id. The old ids stay in git history. For this reason we did these steps on 2026-11-03:
  - We moved the web app to a NEW deployment with a NEW mail secret.
  - We switched Pages to it (MAIL_RELAY_URL and MAIL_SECRET) and rebuilt.
  - We retired the old deployment. Its address now answers 404.
  - We checked the new address without email. It answers bad_request to a bad recipient with the new secret. It answers unauthorized with the old secret.
- `tests.test-server.unauthenticated-sql-on-all-interfaces` (Fixed): tests/support/test-server.ts listens on 127.0.0.1 only.
- `worker.admin.merge-ignores-owner-and-admin-roles` (Fixed): mergeProfiles refuses when one account is the owner or an admin (error admin_account).
- `worker.admin.merge-redirects-signin-without-proof` (Fixed): On 2026-11-03 we excluded admin accounts and followed the chain correctly. Since 2026-11-04 (ADR-45), an admin only asks. The merge happens when the signed-in owner of the target account accepts it (`POST /merge/respond`). A request lapses after 7 days. Any other session gets 404. Residual risk: a person accepts a request for an address that they do not know.
- `worker.admin.queue-shared-phone-quadratic-fanout` (Fixed): Each profile lists at most 5 other profiles that share its number.
- `worker.admin.remove-admin-not-owner-only` (Fixed): Only the owner can delete an admin. The runbook already said this. The backend normalizes the address as it does on add. Only the owner sees the button for this action.
- `worker.admin.review-approval-not-bound-to-reviewed-version` (Fixed): The admin page sends the updatedAt value that it saw. The backend refuses a record that changed after that (stale). The list refreshes.
- `worker.auth.login-mail-shared-quota-exhaustion` (Mitigated): The backend caps sign-in emails at 60 a day for all people. This keeps 30 of the 90 emails of the relay for decisions, warnings and alerts. Residual risk: a flood can still block sign-ins for one day. Keep Turnstile on. Check /api/health and the Pages variables.
- `worker.auth.login-rate-limit-email-slot-burn` (Fixed): The backend checks the IP of the caller before the address. A refused request no longer uses the slots of the named address. Residual risk: five direct requests an hour for one address still fill its slots. A cap for each address has this limit by nature.
- `worker.auth.magic-link-not-bound-to-requesting-browser` (Fixed): The link no longer signs a browser in by itself. The account page asks the backend whose link it is (POST /login/peek, which does not use up the link). The page shows 'Sign in as <address>?' and waits for a click. The link still works on another device.
- `worker.auth.merge-chain-single-hop-login` (Fixed): Sign-in follows merged_into to the end of the chain. A merge points accounts that an earlier merge moved to the new account.
- `worker.images.unreferenced-uploads-outlive-erase-and-accumulate` (Fixed): The backend deletes a replaced picture when it saves the new one. The daily job deletes unreferenced files that are older than 2 days.
- `worker.img.anonymous-lookup-full-table-scan` (Fixed (migration)): Migration 0005 adds indexes on profiles.photo_key and games.cover_key. Apply it to the live D1 (npm run cloudflare:setup).
- `worker.rules.list-quadratic-dedupe-before-cap` (Fixed): Lists read at most 4 times the cap and delete duplicates with a Set.
- `worker.scripts.build-data-demo-fallback-on-production` (Rejected, guard added anyway): No principal of lower trust can cause it. It needs access to the Pages project. The build now refuses demo data on Cloudflare.
- `worker.store.erase-blocked-by-merged-into-fk` (Fixed): The delete of an account first deletes the addresses that a merge moved into it.
- `worker.store.erase-leaves-activity-pii-and-superseded-pictures` (Fixed (live data)): Delete blanks names, titles, notes and addresses in the activity log. It deletes replaced pictures. The daily backups that exist already keep their copy until they expire (14 days).
- `worker.store.me-exposes-admin-note-and-reviewer` (Fixed): GET /me blanks adminNote and reviewedBy. Admins still see them in the queue.
- `worker.store.setfull-unthrottled-build-and-log-amplification` (Fixed): Marking a game full uses the shared limit of 30 writes an hour.
- `worker.store.unbounded-game-rows-feed-whole-table-reads` (Partly fixed): A profile can have 30 open games. The whole-table reads (public build, admin queue and backup) remain. This is acceptable at this scale. Review it when the site has more than a few thousand games.
- `worker.util.allow-nonatomic-check-then-insert` (Fixed): The limiter counts and inserts in one statement.

Regression tests: tests/unit/security-audit.test.ts has 14 tests. The full unit suite has 78 passing tests. Playwright runs 213 tests on Chromium, Firefox and WebKit. We updated two tests for the new behavior (owner-only admin deletion and sign-in confirmation). They pass again.

## Hardening notes and positive source patterns

We did these items at the same time:

- The CI token has only `contents: read`.
- The preview server no longer crashes on a broken % escape. Its root check has a separator.
- /img/ with a broken escape gives a 404.
- The backend normalizes OWNER_EMAIL like session emails.
- SECURITY.md no longer says that Turnstile protects uploads.
- The build refuses demo data on Cloudflare.

We did these items after the first round (ADR-42):

- The build key moves to an Authorization header. The next release deletes the URL form.
- Turnstile fails closed on https.
- We pin GitHub Actions by SHA and wrangler by version.

We accept one risk, with reasons in ADR-42. The CSP keeps inline scripts. A Next static export cannot use hashes or nonces.

The full hardening lists of the hunters are in coverage-ledger.json (`hardening` on each unit).

## Coverage summary

- covered: 5
- candidate: 14
- **Units:** 14 came from reconnaissance. The first critic added 4. The second critic added 1. The hunters hunted it and rejected its candidate. coverage-ledger.json lists the excluded blocks and their reasons for each unit.
- **Validators:** The coverage ledger and the findings both pass. We used Windows copies of the validators. Node on Windows has no O_NOFOLLOW and no O_NONBLOCK. The copies check for symlinks with lstat instead.
- **Deviations from the method:**
  - Hunters and verifiers read their selected blocks from an assignment file. The prompt did not contain the blocks.
  - Hunters wrote their result JSON to their own scratch folder.
  - The run needed no artifact promotion, because it had no local checks.
  - One verifier returned malformed JSON for result 13. A fresh verifier ran it again, as the skill requires.
  - The Phase 5 verifiers read the audited commit with read-only git, because the fixes had already changed the working tree.
  - Two records got corrections of wording only in Phase 5.
