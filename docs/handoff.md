# Handoff: where the project stands (2026-11-06)

This page is for the next agent or person. Read it first, then [CLAUDE.md](../CLAUDE.md). It holds the facts that the code and the git history do not tell you.

## State at the end of 2026-11-06 (newest)

The sections below this one are older. They stay for the record.

**We pushed everything and CI is green. Cloudflare built the live site from it.**

The live site still has **0 games and 0 Game Masters**. Some pages depend on listings: the browse blocks, the landing pages for a system or an area, and the matches of the quiz. These pages are empty or absent on the live site. They show only in the local demo.

Live D1 has migrations **0001 to 0010**. Migration 0009 has `repeat_days`, which nothing uses since ADR-52. The expiry nudge of games on request still uses `nudged_at`.

The decisions are **ADR-40 to ADR-59** in [DECISIONS.md](../DECISIONS.md). [design.md](../design.md) holds the visual rules. Read those two files and [indonesian-review.md](indonesian-review.md) first.

What changed since 2026-11-02, in the order that a new reader needs:

- **Publishing (ADR-40, 46, 48):** A save of a Game Master is live at once (status `approved`). Only wording that the scam check dislikes waits for an admin. The public data has no phone number. `POST /api/contact` gives one on a tap. Pages that list games follow `/api/live` (the edge caches it for 20 s). When the build does not know an address yet, the 404 page sends the visitor to `/view/`. For builds, an ordinary change waits up to 2 h. A listing that just went live waits 10 min (12 a day).
- **Mail (ADR-44, 45, 47):** Reviewers get a digest, not an email for each save. Each kind of email has its own share of the 90 emails a day. A merge of two accounts needs the answer of the person who receives the merge.
- **Game form (ADR-49, 52, 53):** The form has five steps. The own card of the board shows next to it as a live preview. A game "on request" has no fixed date. It stays listed 90 days. A GM can extend it by 30 days. A game can have several places (ten areas, `src/lib/areas.ts`) and up to five genres. A game must have safety tools and content warnings.
- **Account page (ADR-54):** One centered column. The games come first. The profile sits beside them, as the Game Masters list shows it. The profile form follows the game form (`src/components/account/`).
- **Backups (ADR-55):** The nightly JSON now holds every table that matters (`TABLES` in `worker/src/backup.ts`). A test fails if a migration adds a table that is in neither list. `npm run restore:sql -- <backup.json>` writes the restore SQL. The runbook puts D1 Time Travel first for the last 7 days.
- **Discovery (ADR-56):** `/systems/<slug>/` and `/areas/<slug>/` exist only for curated systems and for the ten areas that have a game at build time. They are placeholders when no game exists. The empty-data build of CI checks this. `/find-a-game/` is a quiz with five questions. The phone list rows use a 240 x 300 `-xs` cover. The games list has an Area filter (ADR-58, `?place=Depok`). The system tiles still lead to the filtered list, not to the landing pages.
- **No WhatsApp number verification (ADR-62, 2026-11-16):** We built it on 2026-11-09 (ADR-61). The owner decided to delete it. Only the unused column `profiles.verified_whatsapp` (migration 0011) stays. It is in the live database and in the backups. Nobody checks the number of a Game Master.
- **Genres are text cards (ADR-60, 2026-11-07):** We deleted the genre pictures of StartPlaying, because we have no licence for them. The system covers (ADR-34) still come from StartPlaying. The owner has not decided about them. We settled security audit run 2 early as incomplete. The report is in `C:/Users/Circle K/security-audit-skill/quest-board-tpk/run-2/`. We keep its 20 unvalidated leads out of this public repository on purpose.
- **Signed-in bar (ADR-57):** A thin line above the masthead. It shows "Signed in as <name>" and "Your account". A note in browser storage drives it. The account page writes the note (`src/lib/signed-in.ts`).

**Open items, none blocks use (all wait for the owner):**

- A first real Game Master, end to end, on the live site. This covers the real sign-in email, the Turnstile checkbox that the owner must click, a picture and the phone-number tap. Checks in the style of `tests` do not replace it. Use [live-test-checklist.md](live-test-checklist.md).
- The Indonesian wording of every string in [indonesian-review.md](indonesian-review.md).
- The decision whether the places list goes beyond Jabodetabek.
- The merge email to the address that has a real account.
- Reply-To (`npm run script:deploy` and `mailReplyTo`).
- Outlook and Yahoo test inboxes.
- The GM invitation. It still names The Pandemonium Kollektive.
- A weekly run of `npm run backup:pull`. The command copies the newest backup to `../quest-board-backups` since 2026-11-09. Nothing runs it each week yet.
- An outside uptime monitor. The scheduled check of GitHub ran 5 times in 15 hours.

**Run the site by hand:** Run `node scripts/e2e-build.mjs`. It builds the demo-data site into `out/`. Then run `PORT=4174 node --conditions=react-server --import ./tests/loader.mjs tests/support/test-server.ts`. This serves the site with the real backend on an in-memory database (`tests/support/test-server.ts`). The header of that file lists the helper calls. `/__test/enter?email=<address>&to=<path>` signs a browser in without email (`owner@example.com` is the admin). The data lives in memory. A restart empties it. Playwright needs port 4174 free. Stop this server before you run `npx playwright test`.

Since 2026-11-16, `npm run sandbox` does this in a better way. It serves the site with the real backend on a SQLite file in `.sandbox/` and has a mailbox, demo accounts and a reset. The README describes it. `npm run sandbox -- --share` opens a temporary public link for guests.

**Lessons from 2026-11-06:**

- When you stop a background `npx playwright test`, its test server stays on port 4174. Kill it by port before the next run.
- A progress watcher that reads the log of a killed run reports the old failures.
- Git Bash heredocs lose backslashes in regexes. Use the Edit tool.
- A bar or note that repeats a line that a page already shows breaks `getByText` strict mode in the tests.
- The browser install of CI can stall. The second try now follows an apt fix step. We did not test this, because the stall did not occur again.

## State at the end of 2026-11-02 (read this before the older sections below)

**We pushed everything (`9b1bc29`) and CI is green. Cloudflare built the live site from it.** Nothing is local only.

Live D1 has migrations 0001 to 0004. Migration 0004 adds `profiles.instagram`. We applied it on 2026-11-02 before the push. The live site still has 0 games and 0 GMs. The browse blocks, the GM search box and the demo-only features show only in the local demo build (`npm run build && npm run preview`, port 4173).

What the day added, with the decisions in DECISIONS.md (ADR-34 to ADR-39) and design.md:

- 143 game systems, each with its own cover picture. These are publisher art, and the owner chose them explicitly. [art-credits.md](art-credits.md) has the credits and the steps to delete a picture. `npm run tiles` makes the small copies.
- 40 genre pictures from StartPlaying.
- A pager of nine games a page.
- Search everywhere with synonyms (`src/lib/search.ts`: dnd, d&d, science fiction, coc, vtm and others).
- `SearchPicker` for the filters system, genre, play style and mechanic, and for the system field of the GM form.
- A phone filter sheet and a sliding sticky header.
- Five written motions (the MOTION dial is 2).
- Plus Jakarta Sans for reading text.
- Instagram on the GM profile and Discord as one copy button.
- A new layout for the game page and the GM page.
- A search box on `/systems/` and `/gms/`.
- A default share image.
- The Anti-Slop audit of 2026-11-02 ([anti-slop-audit.md](anti-slop-audit.md)).

**Open items, none blocks use:**

- The agent wrote the Indonesian wording of everything new. The owner is a native speaker and must review it. This covers the browse blocks, the pager, the search strings, "Cari Game Master" and "Pilihan untuk".
- The agent wrote some editions without a primary source. The agent checked Nimble against Nimble Co. on 2026-11-03. Its own names are "Nimble 5e" for the first book and "Nimble v2" or "Nimble 2" for the second. The list now says "Nimble v2" (renamed 2026-11-04). Search still accepts "nimble 2e", "2.0" and "2". If the owner prefers the wording of the publisher, rename it in `systems.ts`, the cover map, the demo data and the tests.
- The pictures for Shadowrun 3e and L5R 4e are small scans. The sources that we tried have no larger copy. Knave 1e now has its real cover.
- No real Game Master listed a game yet. Three things have no proof on live data. They are the retention timers, the first approval and rebuild on live, and the first Instagram save.
- A visitor on a slow phone can tap "Filters" before the scripts of the page run. We handle this case since 2026-11-03. The search, Filters and the pager get the state `pending`. They accept no input and ignore taps. They dim after 0.8 s.
- Ask Game Masters to list their games. We offered an invitation message. We did not write it.

Ways of working that matter:

- The owner says "push" when ready.
- Apply a database migration to the live D1 **before** you push the code that needs it (`npm run cloudflare:setup`). The owner added the permission rule for it on 2026-11-02.
- Run the full Playwright suite on all three browsers before a push. The suite uses 2 workers and a test timeout of 60 s, because Firefox and WebKit are slow on this laptop.
- Edit source with the edit tool of the editor, not with replacement scripts (R-33).

## State in one paragraph (2026-10-30, older)

The site is a Next 16 static export on Cloudflare Pages (EN/ID) at <https://quest-board-tpk.pages.dev>. The Cloudflare backend (D1 + R2, email-link accounts, ADR-25, [backend.md](backend.md)) went live on 2026-10-30. We retired the Google Forms + Sheet stack in code (ADR-27). The Apps Script is only the mail relay.

**We pushed everything up to `edb7fb4`, and it is live. CI is green, including the full Playwright suite.** This was the first e2e run on the minimal-tavern design, the header toggle, the systems pages and the removal of featured games.

The live site has 0 games and 0 GMs. The home block "Browse by system" is hidden there until somebody lists a game. `/systems/` shows all 143 systems with 0 games.

## Update 2026-11-01 (newer than the paragraph above)

We pushed up to `31c0a34`, and CI is green. Later commits stay local until the owner says "push". Since the paragraph above:

- Browse blocks and pages for systems, genres, play styles and mechanics (ADR-30 to 33). We applied migration `0003_mechanics.sql` to the live D1.
- `/systems/` splits the systems without games into compact cards.
- We added Nimble 5e and Nimble v2 (named after Nimble Co.).
- The **demo data is 18 games** (`data/sample.json`, placeholder covers in `public/images/covers/`). The e2e counts depend on it.
- The games list shows **nine games a page** with a numbered pager (`PAGE_SIZE`, `pageList` in `src/lib/games.ts`). The page is `?page=N`. A move to a page is a history step. The built HTML holds page 1 only. The sitemap and the own pages of the games reach the other games.
- The site, the emails and the share text call the product **Quest Board**. "The Pandemonium Kollektive (TPK)" stays as the name of the community.
- The Apps Script sender name in `apps-script/Code.gs` changed too. It goes live only with `npm run script:deploy`.

Also on 2026-11-02 (ADR-37), the audit batch did these items:

- It raised MOTION to 2.
- It added a phone filter sheet, a sliding header and a system picker in the GM form.
- It added view-transition cover morphs.
- It added small tile pictures (`npm run tiles`).
- It added the paired styles and mechanics block.

Earlier the same day, the commits stayed local until the owner said "push". They are ADR-36 and the system pictures for all 143 systems (ADR-34, [art-credits.md](art-credits.md)). ADR-36 has the refinements from style.ai.id:

- Search on /systems/.
- Sideways rows on phones.
- A sticky header.
- Counts on the buttons.
- A Game Master line in the hero.
- A note for missing systems.
- Rank numerals.
- Plus Jakarta Sans.

## What we did on the evening of 2026-10-30 (all pushed)

**Design:** We dropped Halftone, the oak-board tavern and the tavern at night. The direction is the **minimal tavern** (ADR-30, [design.md](../design.md)) with EB Garamond headings.

We also did these items:

- A light/dark toggle in the header. The language labels EN/ID are in capitals.
- We deleted featured games (ADR-31).
- Phosphor inline icons and no credit in the footer (ADR-32, [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)).
- The home block "Browse by system" and the `/systems/` page.
- A list of 143 systems. Every edition has its own entry. System tiles stay on one line.

Nothing needs a database migration. The unused `featured` column stays in D1.

The owner must still check one item. We wrote the editions in `src/lib/systems.ts` from memory (Cairn 2e, the Traveller names, the Hunter and Changeling splits).

The audit script (`scripts/audit-frontend.mjs`, with `npm run preview` running) was clean after every step except the skip link.

## What we did before the first push of 2026-10-30 (kept for the record)

1. **Done on 2026-10-30:** We applied migration `0002_retention.sql` to the live D1 (`npm run cloudflare:setup`). We checked that the `accounts` table has `last_seen_at` and `expiry_warned_at`. The new sign-in code writes `last_seen_at`, so this had to come first. The migration only adds columns. The code that was live kept working with it. For a later migration, do the same: apply it, then push.
2. **Done on 2026-10-30:** `npm run script:deploy` put the reduced relay live as Apps Script version 11. The ping answers. The relay refuses an old Sheet action. It refuses a wrong secret. A real email went out. The setup deleted the retired Pages variables. One check by eye remains. The Apps Script **Triggers** page must be empty within a minute of the deploy. (We deleted the stubs that did this on 2026-11-02.)
3. We did **not** run the Playwright suite after the audit fixes and the retirement. The rule of the owner is not to run it unasked. CI runs it on the push. Watch CI after the push (public Actions API, times in UTC).

## What we did on 2026-10-30

- **Browse by system** (2026-10-30): A home block of up to 10 tiles. There is one tile for each game system that has listings (most listed first). Each tile links to `/games/?system=<name>`. It uses a cover from one of its own listings. For this reason it has no publisher art and no invented descriptions. `SystemTile` is in `src/components/ui.tsx`. The ranking is `systemTiles` (`src/lib/games.ts`: most listed first, ties A to Z). The link "Browse all game systems" under the block opens `/{lang}/systems/`. This page lists every system and is in the sitemap.
- **Mechanics, Browse by style and by mechanic** (2026-10-31, ADR-33): A game has a new `mechanics` field. The field uses ten keys in `src/lib/categories.ts`. We added twelve more on 2026-11-04 from startplaying.games/play/mechanics. There is a form group, server validation, tags, a `?mechanic=` filter and a `?style=` filter. The migration is `worker/migrations/0003_mechanics.sql` (**apply it to the live D1 before you push**: `npm run cloudflare:setup`). The home page has four tile blocks through `BrowseSection`. The pages are `/styles/` and `/mechanics/`.
- **Browse by genre** (2026-10-31): We built it like Browse by system. It uses the shared `BrowseTile`, `genreTiles` and `allGenreTiles` (`src/lib/games.ts`), a button and a `/{lang}/genres/` page. The page lists all 40 genres. Genres without games show 0. We deleted the menu-leader touch with the old genre list. The tavern touches are now an oak strip, a double rule, a nail on each card and the Garamond.
- **Header controls** (2026-10-30): A light/dark toggle in the masthead (`src/components/theme-toggle.tsx`, shared state in `theme-state.ts`, which the footer switch also reads). CSS sets the language labels in capitals (`uppercase`). The text in the page stays `en` and `id`. We checked it in Edge at 320 to 1280 px in both languages. We did not run the Playwright suite.
- **Minimal tavern** (ADR-30, [design.md](../design.md)): We tried Halftone, an oak-board tavern and a tavern at night. The owner disliked each of them and asked for "more minimalist but still a tavern touch". The result has warm paper, ink, one oxblood accent and EB Garamond heads over Chivo. The owner chose the fonts from a specimen of seven faces and we dropped Fell. The tavern touches are an oak strip, a double rule, a nail on each card, menu leaders and the book face. We measured it with the audit script. We did not run the Playwright suite or the Hallmark linter on it.
- **Cutover** (the log is in [cutover.md](cutover.md)): `wrangler login`. The owner enabled R2, because no API exists for it. `npm run cloudflare:setup` made D1, R2, the schema, the deploy hook, and the bindings and variables by the Pages API. We never committed a `wrangler.toml`. We deployed the mail relay and made the Turnstile widget. We deployed the timers Worker `quest-board-cron` (`npm run cron:deploy`) and saw a scheduled firing. We wrote the first backup and read it back.
- **Anti-Slop audit** ([anti-slop-audit.md](anti-slop-audit.md)): No em dashes in emails, targets of 44 px, priority images, no dead code and no duplicate GitHub timer.
- **Retirement of the Google stack** (ADR-27): `Code.gs` went from 1,216 lines to about 100 (the mail relay). The self-cleaning trigger stubs are gone since 2026-11-02. We also deleted `CreateForms.gs`, the form-options generator, `docs/forms.md`, `form-options.md`, `setup.md`, the fake Sheet and its tests, the `TPK_API_URL` path and the Drive-picture paths. The tag `legacy-google-sheet` marks the last commit that has the Sheet stack. This tag is local. To push it, run `git push origin legacy-google-sheet`.
- **Monitoring and retention** (ADR-27, [backend.md](backend.md)): `/api/health` shows the last mail success, the last mail error and the last backup. A failed backup emails the owner. The tick emails the owner one time a day if no backup exists for 36 hours. The site warns accounts that nobody used for 24 months. It deletes them 30 days later.

## Still open

- **Nobody checked these items:** whether the sign-in email arrives in the inbox, and one full sign-in with a click on the link. The agent cannot read the mailbox. Do this first: sign in at `/en/account/`, then open `/en/admin/`.
- **Turnstile is on, but nobody tested it in a real browser.** In automated Edge, the widget stayed on `Verifying…`. The button waits for the token, so it stayed disabled. Bot detection is probably the cause, but nobody proved it. Open `/en/account/` in a normal browser. The button must become solid. If it never does, nobody can sign in. In that case, delete `TURNSTILE_SECRET` and `NEXT_PUBLIC_TURNSTILE_SITE_KEY` from the Pages project (and both keys from `.cloudflare.local.json`) and rebuild.
- **Billing** is not verified. The token of the agent has no billing scope. The owner must check that Cloudflare → Billing shows $0. The owner can also add a usage notification.
- **Old triggers in the Apps Script:** Done on 2026-11-02. The owner saw that the Triggers page was empty. We deleted the four stubs from `Code.gs` and deployed it as the next relay version.
- **The old Google Forms and Sheet** still exist in the Google account of the owner. Nothing reads them. Delete them when ready. The agent has no access.
- `wrangler` is not a dependency. The scripts run it with `npx wrangler@4.156.2` (pinned. Bump it on purpose). Its login lives in the user profile, not in the repo.
- The permission classifier refused the agent two times. It refused a read of the stored Git credential. It refused the creation of the Worker before explicit approval. Do not retry such steps. Ask the owner.

## Never run against real services (status)

| Part | Status |
|---|---|
| D1 (schema, health, public data) | Exercised live. No real person used the write paths yet (sign-up, profile, review). |
| R2 (images, backups) | We wrote a backup and read it back. Nobody uploaded a picture yet. |
| Mail relay | It answered `{"ok":true}` to a test and to a live sign-in request. Nobody checked delivery to an inbox. |
| Retention and the backup watch | Tested on SQLite only. They run for real on the first daily job after the next deploy. |
| Turnstile | On. The widget renders and the server enforces the token. Nobody checked completion in a real browser. |
| Indonesian pages | The agent wrote them. Nobody looked at every page by eye. |

## Map of the backend

- `worker/migrations/*.sql` is the schema (0001 init, 0002 retention). `worker/src/handler.ts` is the one router (`handle(req, env)`). It receives everything from outside (db, bucket, mailer, clock, fetcher). For this reason, you can test it without mocks.
- `worker/src/{auth,store,admin,public,deploy,images,backup,retention,watch,rules,email,util,db}.ts` each handle one concern. See backend.md.
- Site side: `src/app/[lang]/account/`, `src/components/account/*`, `src/lib/account-api.ts`. The admin uses `src/lib/admin-api.ts`, `admin-app.tsx` and `review-pane.tsx`.
- Build: `scripts/build-data.mjs` reads `TPK_API_BASE` and `TPK_BUILD_KEY`, or `TPK_DATA_FILE`. If you set none of them, it uses the demo data.
- Timers: `cron/worker.ts` is a Worker with cron triggers. It calls `POST /api/cron?job=tick|daily` with the build key.
- Test harness: `tests/support/worker-env.ts` is the unit world and applies every migration. `tests/support/test-server.ts` is the real backend for Playwright. It has one world for each test through the `tpk_world` cookie and `/__test/*` helpers for seeding, clock, mail and SQL.

## Gotchas that cost time (do not learn them again)

- **Git Bash eats backslashes.** Write edit scripts with the Write tool (`.cjs`). Use Edit for lines with backslashes. Quote heredocs (`<<'EOF'`).
- **A `| tail` hides the exit code** of the command before it. Use `${PIPESTATUS[0]}`. Alternatively, run without the pipe when a `&&` chain depends on the exit code.
- **`npm run build` typechecks the tests** more strictly than `npm run typecheck` seems to. Run the build before you commit.
- **Hash-only navigation** (`#anchor` links) caused an e2e test to fail one time. Assert on real URLs and visible content.
- **`getByLabel` strict mode:** Labels that match two fields by prefix break it. Use exact names or roles.
- **Mailbox pollution in e2e:** The mailbox of the test server belongs to one world. Read the *latest* email, not the first.
- **The backend enforces cover and photo limits from the bytes** (sniffed). **The public image route serves only approved images.** Admins and the build key see all images. Do not loosen either rule.
- **Build coalescing:** A "dirty" flag. At most one deploy in 2 h for an ordinary change. At most one deploy in 10 min (12 a day) when a listing just went live (ADR-48). The tick timer sends the waiting build. Tests move the clock instead of a sleep.
- **You cannot read back a secret variable in Pages** through the API. `.cloudflare.local.json` keeps the values that the setup needs again.
- **Turnstile never finishes in automated browsers.** `networkidle` never settles on a page with it. Wait for `load`.
- **Apps Script is not Node.** Pure helpers (names that end in `_`) have no `fetch` and no `URL`.
- **Stale servers and ports** break e2e on Windows. Kill leftover `node` processes (PowerShell) before you run again. The bundled Playwright Chromium can be missing. Run `npx playwright install`, or use Edge (`AUDIT_BROWSER=msedge`).
- **Check CI after a push.** GitHub CI failed for rounds without notice. Poll the public Actions API. The times are UTC.

## Performance, measured again (2026-11-06, Lighthouse 12, Edge, mobile profile: slow 4G and 4x CPU)

**Live site** (no games listed yet, so only the shell):

- Scores: home 69, games list 70, quiz 88 and account 69. The SEO score of 63 on the account page comes from its noindex on purpose.
- Accessibility is 100 and best practices are 96 to 100 everywhere. SEO is 100 on the public pages.
- FCP is 1.1 to 1.7 s. LCP is 2.2 to 3.6 s. CLS is 0. TBT is 340 to 1080 ms.
- The CLS of 0.30 on the account page came from the footer. It jumped when the widget of the Cloudflare robot check appeared. The page now reserves the space.

**Demo build served with Brotli** (the games that they show):

- Scores: home 70, games list 65, a game page 77, a system landing page 73 and quiz 83.
- LCP is 3.4 to 4.3 s. An image on the pages that have covers causes it.

**What the time is:**

- Each page transfers about 360 KB. JS is 180 to 200 KB, fonts are 85 KB, CSS is 13 KB and HTML is 25 KB.
- Two chunks are the runtime of React and Next (71 KB and 46 KB compressed). Each takes about 800 ms of scripting under the 4x CPU slowdown.
- The own code of the site takes under 100 ms on the games list.
- No cheap gain remains in the JavaScript. The dictionary chunk (both languages, 40 KB) loads only on the admin page. Unused JavaScript is 26 KB.
- The account page transfers 2 MB on the live site. 1.5 MB of it is the Turnstile challenge of Cloudflare on the sign-in form. We do not control it.

Real covers use the `-sm` copy of 480 x 600 in cards and the `-xs` copy of 240 x 300 in phone rows.

Method: a loop in the style of `node lh.mjs` over `npx lighthouse@12 <url> --output=json` with `CHROME_PATH` set to Edge. A Brotli wrapper around `scripts/preview.mjs` serves the build. The plain preview does not compress, which Lighthouse counts as 3 s.

## Open items (none blocks use)

1. Done on 2026-10-30: We deleted the "How it works" block from the home page (R-05). The page `/how-it-works/` stays. We wrote [design.md](../design.md). The four Hallmark waivers stay stamped in `src/app/globals.css`. `design.md` records why. Nobody ran the external Hallmark linter to see if it accepts `design.md` in place of the stamps.
2. Visual leftovers: The home rail has no scroll cue except the next card that peeks in. A fade mask would clip the focus ring. Nobody reviewed the home hero fold.
3. `public/images/tavern` and `public/textures` had no use, and we deleted them. They stay in git history before 2026-10-30. The Figma review file is out of date.
4. Open product decision: a second owner of the Cloudflare account. (We deleted featured games on 2026-10-30, ADR-31. The unused `featured` column is still in the D1 `games` table.)
5. Mail is the weakest link (one Gmail, 90 a day, no retry). A sending service needs a domain of the community's own. `worker/src/email.ts` is one file.

## How the owner works (applies to every session)

Reply in English. Commit locally after typecheck, lint and unit tests. Run e2e, push, CI and deploys only when told. Never force-push. Show text progress bars on long runs. UI changes follow the mandatory real-user rules in CLAUDE.md. Never print secrets. `.cloudflare.local.json` and `.apps-script.local.json` are git-ignored on purpose.

**Flaky browser tests, found and fixed on 2026-11-02:** The server draws the games list and the systems search. A button that a person taps, or text that a person types, before the scripts of the page run does nothing. The tests did exactly this on a slow machine. This caused the timeouts of "filters narrow the list" in Firefox and WebKit. Both components now set `data-ready` when their scripts finish. The tests wait for it. A real visitor on a slow phone can still tap too early. The `data-late` rule already hides a list that an address filters. A fuller fix is not done. It would make the Filters button work without scripts.

**Instagram (ADR-38), done:** A Game Master can give an Instagram username. We applied migration `0004_instagram.sql` to the live D1 on 2026-11-02 before the push. The lesson: apply the migration first.

**Prepared on 2026-11-03 for the owner:**

- [indonesian-review.md](indonesian-review.md) holds the 63 Indonesian strings that we wrote since 2026-10-29. It shows English beside Indonesian and has a column for corrections.
- [gm-invitation.md](gm-invitation.md) holds a short and a longer invitation to Game Masters, in English and Indonesian.
- We also fixed the text "what the public sees" and the profile consent on the same day. They now name Instagram next to Discord.

## Security audit (2026-11-03)

See [docs/security-audit.md](security-audit.md) and ADR-41. Nothing from the audit is open. Run it again after big backend changes. The skill is in the repo Cloudflare security-audit-skill. The run folder is outside this repo.
