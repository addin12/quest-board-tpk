# DECISIONS: why we built Quest Board TPK this way

Each entry has a context, a decision and consequences. Add an entry when a choice affects the whole project or can surprise a newcomer.

## ADR-1: No bookings, no payments, no accounts (2026-10-26)

**Context.** v1 let players book seats and tracked payments. A volunteer community must run all of this and must earn trust for it (accounts, passwords, refunds, scams). Players and GMs already talk on WhatsApp.

**Decision.** The site is a noticeboard. It has listings and a "message the GM" button. Everything after the first message is between people.

**Consequences.** Nothing can leak except public listings and the public contact details of the GMs. There are no booking conflicts and no payment disputes in our hands. The cost: we cannot tell whether a game is full.

## ADR-2: Static site, with a Google Sheet as the database (2026-10-26)

**Context.** The system must be free for a community. It must need no credit card and no server to keep alive.

**Decision.** Next.js static export on Cloudflare Pages. The data comes from two Google Forms into one Sheet. A Google Apps Script bound to the Sheet is the only backend. It serves the public JSON and the admin API.

**Consequences.** The system is free. Nothing needs a patch or a backup, because Google keeps the history of the Sheet. The build puts the data into the site. An approval is therefore live after a build (about 1 to 3 minutes), not at once. Apps Script has quotas (see docs/runbook.md). They are far above what a community needs.

## ADR-3: Admins review on our own page, not in the Sheet (2026-10-26)

**Context.** Curation in a spreadsheet means that you read many columns. There is no preview, no check, no email to the GM and no audit trail that you can trust.

**Decision.** A review page (`/en/admin/`) has these functions:

- A queue and a preview of the card.
- Automatic checks.
- One-click approve and reject with reasons, and undo.
- Bulk approve and keyboard shortcuts.
- Admin management.

The page signs in with Google. The script checks the ID token and checks the Admins tab.

**Consequences.** The page needs a Google OAuth client id. It is free, needs no billing and needs no verification for basic sign-in. To add an admin, enter one email address on the page. The owner is always an admin, so nobody can lock themselves out.

## ADR-4: The script serves only a fixed list of public fields (2026-10-26)

**Context.** The Sheet holds emails, notes and unapproved content. The public endpoint has no login.

**Decision.** `buildPublic_` copies named fields of approved records that did not expire. The build checks the result again.

**Consequences.** A new public field needs a change in three places: the types, the script and the data check. This friction is deliberate.

## ADR-5: Editing a response sends it back to review (2026-10-26)

**Context.** Google Forms lets a GM edit a response through the edit link. A GM could then change an approved listing to anything.

**Decision.** The script hashes the content of each response. A changed hash sets the status back to pending and takes the listing off the site. The script does not depend on a form-submit trigger that fires for edits.

**Consequences.** A fix of a typo takes a listing off the site until an admin approves it again. This is safe but can be slow.

## ADR-6: One language per URL prefix, English by default (2026-10-26)

**Context.** There is no server that negotiates languages. Search engines want one address for each language.

**Decision.** `/en/…` and `/id/…` are separate static pages. `/` redirects to `/en/` (`public/_redirects`). The toggle keeps the page and the filters. The site shows the content that a GM wrote as the GM wrote it.

**Consequences.** The build makes each page two times. An unknown address gets one bilingual 404 (`global-not-found`, an experimental Next flag).

## ADR-7: The browser never talks to Google except on the admin page (2026-10-26)

**Context.** Visitors use slow phones, and privacy matters.

**Decision.** The build downloads the pictures, crops them and converts them to WebP. The site is self-contained. Only the admin page loads the sign-in script of Google.

**Consequences.** A cover appears on the site after the next build. The CSP can be strict (`public/_headers`).

## ADR-8: The build fails rather than publish bad data (2026-10-26)

**Context.** If the script is unreachable or answers with nonsense, an empty site would replace a good site.

**Decision.** `scripts/build-data.mjs` exits with an error. Cloudflare keeps the live deployment. The build drops individual bad records with a warning.

**Consequences.** A broken Sheet never empties the site. The cost is a failed build that you must look at.

## ADR-9: The build copies prefetch files to the names the browser asks for (2026-10-26)

**Context.** Next 16 (static export) writes prefetch data into nested folders but requests dotted file names. Every link logged a 404. After a click on a link, the page title stayed empty.

**Decision.** `scripts/fix-export.mjs` copies each nested file to its dotted name after the build.

**Consequences.** `out/` has a few more files. If a later Next version fixes this, the script finds nothing to copy.

## ADR-10: We generate the form option text from the words of the site (2026-10-26)

**Context.** The script turns the option text of the form ("Urban fantasy") back into the key of the site (`urban`). A slug of the label failed for 4 of 57 categories. A mismatch drops a category without a warning.

**Decision.** `npm run form-options` writes the table from label to key into `Code.gs`. It writes the list of options into `docs/form-options.md`. A test fails when either one is stale.

**Consequences.** To change the English name of a genre, run one command and update the form.

## ADR-11: An address that was live is never dropped: it shows "no longer listed" (2026-10-27)

**Context.** We tested with probe pages. When a page disappears from a deployment, Cloudflare Pages keeps the old address and answers with the last copy for up to 7 days. The headers are `CF-Cache-Status: HIT` and `Cache-Control: public, s-maxage=604800`.

Pages that only change get a refresh at once. We probed again: a changed page replaced a cached page and showed the new version straight away.

We tried four header variants on the probes: `no-store`, `Cloudflare-CDN-Cache-Control: no-store`, `CDN-Cache-Control: no-store` and `s-maxage=0`. They made no difference. The platform causes this, not our headers.

**Problem.** We can reject a listing, or the nightly expiry can delete it. The next build then deletes the listing from the lists, the sitemap and the data. Its own address can still show the old page for days. Nothing from here can purge it. The `pages.dev` zone belongs to Cloudflare. A purge needs a zone of our own.

**Decision.** A tombstone.

- The script records `WasLive = yes` in the Sheet when an admin approves a listing.
- The public data carries two lists of addresses: `goneGames` and `goneGms`. They name listings that were live and are not live now. The reasons are: rejected, sent back to review by an edit, expired, or a replaced profile. The lists drop an address 180 days after the listing went offline. For a game, the 180 days start when the game ended.
- The site builds a page at each of these addresses that says so. The page has no title, no details and no contact. It has `noindex` and is not in the sitemap.
- The page changes instead of vanishing. For this reason Cloudflare replaces its cached copy at the next build.
- Only listings that were once public get a page. A pending title never appears.

We did not choose two options. One was to accept the delay. The other was to buy a domain of our own and purge after each build. This costs money.

**Consequences.** There is one more Sheet column (`setup()` adds it and `sync_` fills it for anything that is already approved). There are at most a few hundred more tiny pages. There are new texts (`gone.*`). Pages that we deleted before this existed can still linger up to 7 days. Cover images of deleted games can also linger. You can find the images only through a page that no longer shows them.

## ADR-12: The Google app stays in "Testing" (2026-10-27)

**Context.** Admin sign-in uses a Google OAuth client. To move the app to "In production", the app needs a home page, a privacy policy and terms. They must sit on a domain that someone registered under Authorized domains. `pages.dev` is a shared domain and nobody can register it. Without this, the Publish button stays off. A domain costs money. The community edition must stay free.

**Decision.** Keep the app in Testing. List every admin under Audience → Test users (up to 100). The page only signs people in, so the 7-day limit on Testing tokens does not matter.

**Consequences.** To add an admin, do two steps: Test users and the Admins tab. The Admins tab says this. Admins see the screen "has not verified this app" of Google one time. If the community gets its own domain, publishing needs a change in Google Cloud and a privacy page and a terms page. Nothing else changes.

## ADR-13: The public data needs a secret build key (2026-10-27)

**Context.** The web address of the script must be public, because the admin page calls it from the browser. `?action=public` returns the WhatsApp numbers of the GMs as plain data. Anyone who found the address could read all of them in one request.

**Decision.** `?action=public` answers only a request that carries `key=<BUILD_KEY>`. This key is a script property that `setup()` creates. The key lives in `TPK_API_URL` at Cloudflare. It never lives in a `NEXT_PUBLIC_` variable. Without a key, the endpoint stays closed. The comparison does not stop at the first difference. `rotateBuildKey()` replaces the key.

**Consequences.** You must keep one more value right in `TPK_API_URL`. A wrong value fails the build, and the live site stays up. The numbers are still in the built pages in a hidden form, as before. The key closes only the route for a bulk read.

## ADR-14: The script matches Sheet columns and tabs loosely (2026-10-27)

**Context.** The owner edited the generated forms: capitals, "Session Date", "Schedule Notes" and a new title for the cover question. Exact matching would report most columns as missing.

**Decision.** Capitals, spaces and punctuation do not matter in column titles and tab names. Three renames are aliases in `COLUMN_ALIASES`. A test uses the real headers of the owner.

**Consequences.** You can reword the forms freely within this rule. A new wording needs an alias. `setup()` still reports a column that it cannot find.

## ADR-15: A site with no listings still has one page per route (2026-10-27)

**Context.** `output: "export"` refuses a dynamic route that has no pages. The first deploy failed against the empty Sheet.

**Decision.** `slugParams` builds one placeholder page when there are no items. The page shows "not found" and has `noindex`. It is in no list and no sitemap. CI builds the empty-Sheet state (`TPK_DATA_FILE=data/empty.json`) and checks it.

**Consequences.** `/en/games/none/` exists. A real slug always ends in `-` and four characters, so it never clashes.

## ADR-16: A script creates the forms (2026-10-27)

**Context.** To build two forms of about 30 questions by hand from a document is slow and error-prone.

**Decision.** `apps-script/CreateForms.gs` creates the forms, the Sheet and the report form. It uses the same option lists as the site (`npm run form-options`). A test keeps its question titles equal to the columns that `Code.gs` reads.

**Consequences.** The scripting service of Google cannot add file-upload questions. It cannot choose "Verified" email collection. For this reason each form has two documented manual steps. The script is not part of the backend and runs one time.

## ADR-17: The Sheet has a weekly backup to Drive (2026-10-27)

**Context.** The Sheet is the whole database. One deleted row or tab loses listings.

**Decision.** `backup()` (a timer on Monday) copies the Sheet into the Drive folder *Quest Board TPK backups* and keeps the newest 8 copies. To restore, paste the rows back ([runbook](docs/runbook.md)).

**Consequences.** The copies hold personal data in the own Drive of the owner. The forms still keep their own response history. This is a second source.

## ADR-18: Stay on Cloudflare Pages for now (2026-10-27)

**Context.** The dashboard calls the Pages flow "legacy" and steers new projects to Workers. Workers needs a config file in the repo. The rebuild of the script relies on a Pages deploy hook.

**Decision.** Stay on Pages. Review this when Cloudflare announces an end date for Pages. Review it also if the deploy hook has no Workers equivalent that we can use.

**Consequences.** A later move needs one config file and a new hook address in the script property `DEPLOY_HOOK`.

## ADR-19: Visit counts, if wanted, come from Cloudflare Web Analytics (2026-10-27)

**Context.** The community may want to know whether people use the board. A script of our own or a cookie would need a privacy page and a consent banner.

**Decision.** Allow Cloudflare Web Analytics in the Content-Security-Policy (`script-src` and `connect-src`, one host each). It is cookieless, holds no personal data and is free. The owner switches it on in the Cloudflare dashboard, not in code. It does nothing while it is off.

**Consequences.** The policy allows two more hosts. The counts are page views and countries, not people.

## ADR-20: The Sheet keeps its own audit trail, the Activity tab (2026-10-27)

**Context.** After a script update, two test rows with a decision went back to "pending" with empty review cells. Nothing recorded the reason. The Sheet is the whole database. It has no history of its own except the version history of Google.

**Decision.** `logEvent_` appends a line to an *Activity* tab for each of these events:

- Each status change that the script makes. These are a new submission, an edit that goes back to review, a row that somebody approves by hand and a replaced profile.
- Each admin decision and change.
- Each admin that you add or delete.
- Each rebuild request, backup, key replacement and `setup` run.

A line holds the time, what happened, the kind, the id, the title, the detail and who did it. The script stores titles and details as plain text. A title that starts with `=` cannot run as a formula. A failing log never breaks the work. The tab keeps the latest 5,000 lines.

**Consequences.** A status change with no line is a hand edit in the Sheet. This is a finding in itself. The tab holds listing titles and admin emails. It is private, like the rest of the Sheet. The weekly backup copies it. The script does not log refused sign-ins, because they could flood the tab.

## ADR-21: clasp deploys the script, with one command (2026-10-27)

**Context.** To update the script, one person with the Google account pasted `Code.gs` into the editor. That person then clicked through a new version by hand, every time.

**Decision.** `npm run script:deploy` does these steps:

- It stages `Code.gs` and the manifest (never `CreateForms.gs`).
- It pushes them with `clasp` of Google (pinned, `@google/clasp@3.4.1`).
- It moves the existing deployment to a new version, so the web address stays the same.

The Script ID and the deployment id live in a git-ignored `.apps-script.local.json`. The staging folder is inside the repo, because clasp refuses a folder that it reaches through a link (Windows temp folders). Before the first push, we downloaded the live project and compared it with the repo. They were identical.

**Consequences.** clasp keeps a Google login token in the user folder. The person who turns it on accepts this and can end it (`clasp logout`, revoke at Google). We cannot run `setup` from here, because it needs an executable API deployment. A change that needs it still ends with one click in the editor.

## ADR-22: The site gets a new design with the Halftone theme of Hallmark (2026-10-28)

**Superseded by ADR-30 (2026-10-31).** We keep it for the record.

**Context.** The medieval-tavern look (wood planks, parchment, Cinzel capitals, a gold accent word and a fireplace hero) read as a themed template. The linter of Hallmark counted 90 Floor failures and 24 reflexes on it.

**Decision.** A full redesign with [Hallmark](https://github.com/Nutlope/hallmark). The Halftone theme has these parts:

- A butter-cream stock, brown-black ink and one vermilion.
- Ultra over Chivo, square wells and a dot screen.
- A derived dark stock, a masthead nav and a statement footer.
- Games as playbills (a cover over a ruled label panel).
- The home page as a Corridor hero, a Rail, an Index, Rows and a closing band.

Content, links, forms, handlers and test hooks do not change. The admin keeps its layout. It takes the palette and one family (an app screen). We stamped the decisions at the top of `src/app/globals.css`. `tokens.css` and `base.css` came from `theme.mjs scaffold`.

**Consequences.** The result has 0 Floor failures and 0 reflexes. Three waivers are on the record in the stamp. The icons beside labels and the tavern hero picture are gone (the stamp lists them). `public/images/tavern/` and `public/textures/` became unused, and we deleted them on 2026-10-30. [design.md](design.md) describes the direction. The icon stylesheet has a Hallmark check stamp. The tavern wording that tests pin (the theme names, "Back to the tavern") does not change.

## ADR-24: Jabodetabek and online only, and a short description of at most 80 characters (2026-10-28)

**Context.** The community plays mostly in Jabodetabek. A city filter and a promise "across Indonesia" suggested a wider reach than the community has. Long one-line summaries were cut in the middle of a sentence on the cards.

**Decision.** The forms offer the six Jabodetabek areas (and *Online only* for the profile of a GM). We deleted the city filter of the site. The home copy says Jabodetabek. The short description (`One-line summary`) has a limit of 80 characters, and the card shows all of it. The long one is `Full description`. The admin page warns about a city outside Jabodetabek and about a long short description. It blocks nothing.

**Consequences.** We changed the live forms by hand (the forms are gone since ADR-27). Older listings keep their longer text until their GM edits it.

## ADR-25: Move to Cloudflare D1 + R2, with our own form and email-link accounts (2026-10-28)

**Context.** Google Forms needs hand edits to change. It needs every GM to sign in with Google. It cannot enforce our rules on the server. The whole system depends on one Google account. The Sheet has no constraints and is slow for tokens and counters.

**Decision.** We chose Cloudflare Pages Functions + D1 (SQLite) + R2 over Supabase. The reasons are one vendor, no pausing and a smaller attack surface, because nothing reaches the database except our code. The new system has these parts:

- An account is a verified email. A one-time link comes by email (Resend is the sender). Turnstile protects against bots.
- Each account has one profile. Each profile has many games.
- The system flags the same WhatsApp number on two profiles. An admin can merge them.
- A GM can mark a game full, delete it or delete their account. Other changes go back to review.
- The admin API keeps its action names, so the admin page changes only its transport.
- Builds have a limit of one in two minutes.

**Consequences.** We write more code ourselves (sign-in, sessions and rate limits) in place of the code of Google. We cannot prove one-person-one-account without paid phone checks, so the admin review stays the backstop. Phase 1 (schema, rules, API and 16 tests on SQLite) is in `worker/`. See [backend](docs/backend.md) for what we did not build yet. The live site keeps running on the Sheet until the cutover.

## ADR-26: Email goes through the existing Apps Script, and the timers through GitHub Actions (2026-10-29)

**Context.** The backend must send sign-in links and decision mails. It must also run a tick and a daily job. We have no domain of our own to send from. A Pages Function has no schedule.

**Decision.** The mailer posts to the new `mail` action of the Apps Script web app. It uses a shared secret and one recipient. The limit is 90 mails a day. The mail leaves from the Gmail of the owner. `script:deploy` puts the secret into the pushed copy. We never commit it. The timers are a GitHub Actions schedule that calls `POST /api/cron` with the build key. We can replace both. `worker/src/email.ts` has one mailer interface. A Worker with cron triggers could replace the workflow.

**Consequences.** The Apps Script and the Google account of the owner stay a dependency for mail. The Forms, the Sheet and the Google sign-in do not remain a dependency. The daily limit of Gmail caps sign-ins plus decisions. A move to a sending service is a change in one file.

**Amendment (2026-10-30).** The timers now run as a Cloudflare Worker with cron triggers (`cron/`, `npm run cron:deploy`) instead of GitHub Actions. The Worker needs no GitHub secret and is on the free plan. GitHub switches scheduled workflows off after 60 days without repo activity. We deleted the workflow file, so only one timer exists.

## ADR-27: We retire the Google Forms, Sheet and Sheet script. The backend watches itself and expires unused accounts (2026-10-30)

**Context.** Since the cutover, nothing read the Sheet. About a third of the source described a system that no longer ran. It also kept a second source of truth for the rules. This part had these items:

- The `Code.gs` of 1,216 lines and its test of 491 lines.
- The fake Sheet, the Forms builder and its option generator.
- Two guides.
- The `TPK_API_URL` and Drive-picture paths in the build.

An audit also found three small gaps:

- The owner could not see a failed mail or a failed backup.
- Nobody would notice a dead timer.
- The system kept accounts forever.

**Decision.**

1. We delete the Sheet stack. The tag `legacy-google-sheet` marks the last commit that has it.
   - `Code.gs` becomes the mail relay only (about 100 lines). We cut its scopes to sending mail and managing its own triggers.
   - The three old time triggers are still in the project of the owner. For this reason `tick`, `nightly` and `backup` remain as stubs. They delete every trigger on their first call. We can delete the stubs when the project lists no trigger.
   - The setup script deletes the retired Pages variables: `TPK_API_URL`, the form addresses, the Google client id and the variable for the Sheet web address.
2. The system records mail results (`meta`: last success and last error) and shows them in `/api/health`.
   - The daily job records a failed backup, emails the owner and fails the timer.
   - The 10-minute tick emails the owner, at most one time a day, when no backup succeeded in 36 hours.
3. The system emails a warning to an account with no sign-in for 24 months. It deletes the account 30 days later unless the person signs in.
   - Admins and the owner never expire.
   - A run handles at most 20 accounts, so a first run cannot use up the daily limit of the mail relay.
   - A sign-in is the only activity that counts.

**Consequences.** There is no path back to the Sheet except the tag. The rules live in one place. Alerts go by email. If the mail relay is the part that broke, the system cannot send the alert. Then `/api/health` is the only place that shows the problem. Retention is a policy that the owner can change. The owner edits two constants in `worker/src/retention.ts`. A move to a sending service instead of Gmail stays a change in one file but needs a domain of the community's own.

## ADR-28: A tavern notice board over Halftone (2026-10-30)

**Superseded by ADR-30 (2026-10-31).** We keep it for the record.

**Context.** The owner asked for the site to look more like a medieval tavern. The look must combine with the existing design and must have no AI slop (checked against Anti-Slop). ADR-22 dropped the first tavern look, because it read as a themed template. It had wood textures behind everything, Cinzel capitals, a gold accent word and a fireplace photograph.

**Decision.** We limit the tavern to parts that do a job in a listing board. It sits on top of Halftone, which stays.

- A timber beam with the wordmark as a signboard that hangs from two chains.
- An oak board (CSS planks) behind the home hero and the games list. Each game is a parchment sheet that an iron nail pins.
- An oak frame around the cover of a game and a nailed contact box on its page.
- The genre index as a chalkboard menu with dotted leaders.
- The standfirst under a head in IM Fell English.

The palette has parchment and oak as the two core colors. Vermilion is the only accent. We derive the dark stock. Sheets keep the own paper and ink of the page on oak through the `--sheet*` tokens.

We made no images, logos or mascots. The textures are CSS. The chain is one inline SVG link (Anti-Slop R-23). [design.md](design.md) gives the reasons for every part (R-31, R-37).

**Consequences.** We measured contrast, overflow and tap targets in both languages, both stocks and both widths with `scripts/audit-frontend.mjs`. We fixed one finding (lazy images above the fold). The skip link remains the known exception. We did not run the Playwright suite or the Hallmark linter on this look. The games list is three cards wide, because four did not fit a pinned sheet. `public/images/tavern` stays deleted. The look uses no pictures.

## ADR-29: We drop Halftone for "tavern at night" (2026-10-30)

**Superseded by ADR-30 (2026-10-31).** We keep it for the record.

**Context.** The owner did not like the Halftone theme (cream stock, fat Ultra heads, a red dot screen and 3 px ink bars, see ADR-22). The owner asked for another direction within the Anti-Slop rules. Anti-Slop R-37 asks for one decisive answer when the direction is open. For this reason we asked one question. The owner chose "tavern at night" over an illuminated manuscript, a stone hall and a calm modern look.

**Decision.** Dark is the primary stock. The idea is a tavern after dark (R-21, the reason of the brand). The light stock is the same room by candlelight.

- **Palette:** Soot and oak with bone ink, and one lantern-amber accent. The amber is bright on the dark stock and a burnt amber on parchment, so it keeps 4.5:1.
- **Faces:** IM Fell English for heads and the wordmark. Chivo for everything that people read. The old-style figures of Fell make dates and prices hard to read, so facts are always in Chivo.
- **Sheets:** Parchment sheets stay parchment with dark ink in both stocks (constant `--sheet*` tokens).
- **Other changes:** We delete the dot screen. The closing call to Game Masters becomes a sheet that we pin on the board. Tags are small rectangles instead of pills. Rules are 2 px. A short note replaces the Hallmark stamps.
- The structure of ADR-28 stays: beam and sign, board, pinned sheets, framed cover and chalkboard menu.

[design.md](design.md) gives the reasons for each part.

**Consequences.** We measured with `scripts/audit-frontend.mjs` (both languages, both stocks, 390 and 1280 px, axe contrast). Only the skip link is under 44 px, as before. We did not run the Playwright suite or the Hallmark linter (we keep its waivers as a note). We did not review the look in the own browser of the owner. The default follows the OS, so a light OS gets the parchment stock. If the owner wants dark as the default for everyone, this is a change of one line.

## ADR-30: A minimal tavern replaces the tavern at night (2026-10-30)

**Context.** We tried three directions in one day. The owner disliked Halftone (ADR-22). The owner then disliked the tavern board over Halftone (ADR-28) and the tavern at night (ADR-29, which the owner chose from four options). The owner asked for something more minimalist that still keeps a medieval tavern touch.

The pattern across the three: the more the page looked like a tavern, the less it worked as a place to find a game. The tavern parts were oak planks, chains, a frame, a chalkboard and parchment sheets.

**Decision.** The page is plain: warm paper, ink, one oxblood accent, space and rules. The covers of the listings are the only color. The tavern is four quiet touches and one typeface. Each has a job (written in [design.md](design.md)):

- A 6 px oak strip at the top and the foot of every page.
- A double rule under the masthead and above the footer and the closing call.
- A nail at the top of each game card.
- Dotted leaders between a genre and its count.
- IM Fell English for headings and the wordmark.

Facts (dates, prices and seats) stay in Chivo, because Fell has old-style figures.

We delete these items:

- The oak board and the planks.
- The hanging sign and the chains.
- The parchment sheets and their tilt.
- The picture frame and the chalkboard menu.
- The dark-first stock. Light is primary again. Dark is the same room after hours.
- The amber accent (it is now oxblood).
- The pinned closing sheet.

Dials: ENERGY 1 / RHYTHM 2 / MOTION 1.

**Consequences.** We measured with `scripts/audit-frontend.mjs` (both languages, both stocks, 390 and 1280 px, axe contrast). Only the skip link is under 44 px, as before. We did not run the Playwright suite or the Hallmark linter (we keep its waivers as a note). We did not review the look in the own browser of the owner. Each touch is one CSS class, so it is easy to turn the tavern up or down. design.md says that a sixth touch needs a written reason. ADR-30 supersedes ADR-28 and ADR-29. `public/images/tavern` stays deleted.

**Amendment (2026-10-30).** The owner disliked IM Fell English. The owner chose **EB Garamond** (medium) for headings and the wordmark. The owner chose it from a specimen of seven faces: Fell, Alegreya, EB Garamond, Lora, Besley, Almendra and Young Serif. Facts stay in Chivo. We now call the touch the book face.

## ADR-31: No featured games, and every listing is equal (2026-10-30)

**Context.** A game could get the mark "featured". It then got a badge on its card and its page and a star in the admin queue. It also got a place ahead of the others in the sort. The owner decided that the board must not favor any game.

**Decision.** We delete the concept from end to end. We delete these items:

- The badge, the page chip, the admin star and the Feature button.
- The sort preference. Lists now show the soonest game first and full games last.
- The `featured` field in the site data, the public API and the admin API.
- The texts "game.featured" and "admin.feature".

The demo data no longer carries it. The `featured` column stays in the D1 table `games` (default 0). Nothing reads or writes it. A migration to drop a column from the live database has no value now. A later migration can drop it.

**Consequences.** The start time alone decides which games appear first on the home page. This closes the open product question "how we choose and cap featured games". An old admin page that stays open in a browser would still send `featured`. The server ignores it.

## ADR-32: Icons are inline Phosphor outlines, and the Flaticon credit line is gone (2026-10-30)

**Context.** The free Flaticon UIcons licence required a visible credit line in the footer. The owner did not want it. The icon font has about 150 glyphs. The screen used only about 18 of them: the contact brands, the theme toggle, and the buttons and notices of the admin page. The genre and style icons appeared only as decoration on the tags of the admin page.

**Decision.** We delete the icon font and its generator (`@flaticon/flaticon-uicons` and `subset-font`). `npm run icons` now copies the outlines of the 18 icons that `src/lib/icons.ts` lists from Phosphor Icons (MIT) into `src/components/icon-data.ts`. `Icon` draws them as inline SVG in the text color.

MIT needs its notice to travel with the code. It does not need a credit line in the page. For this reason the notice is in `THIRD_PARTY_NOTICES.md`, and we delete the footer credit and its texts. We also drop the icons on the genre and style tags in the admin page (text only). The registry has no genre icons.

**Consequences.** The site loads no icon font (three font files fewer). To add an icon, add a line to `src/lib/icons.ts` and run `npm run icons`. The WhatsApp and Discord logos of Phosphor are outlines, so they look lighter than the old filled ones.

## ADR-33: Games get a "mechanics" list, and the home page browses by style and by mechanic (2026-10-31)

**Context.** The owner asked for the blocks "Browse by style" and "Browse by mechanic" next to the systems and genres. Play styles already existed. There was no mechanic field. We asked how it must work. The owner chose a new field over a split of the existing styles.

**Decision.** A game carries up to three **mechanics** from a fixed list in `src/lib/categories.ts`. These are the ten items:

- d20 system, Percentile d100, 2d6 and Dice pool.
- Fate dice, Powered by the Apocalypse and Forged in the Dark.
- Old-school OSR, Card-based, and Diceless or narrative.

- The GM picks them in the listing form.
- The server checks them.
- A new column `games.mechanics` stores them (migration `0003_mechanics.sql`, the same JSON-list shape as styles).
- The game page and the admin review show them as tags.
- A filter `?mechanic=` uses them. The games list also gets a `?style=` filter.

The home page has four tile blocks (system, genre, style and mechanic) from one component (`BrowseSection`). Each has a button to a page that lists every item (`/systems/`, `/genres/`, `/styles/`, `/mechanics/`). Systems use the cover of their soonest listing that has one. Genres have their own engravings. Styles and mechanics use rounded text cards with the name and the count and no picture. The owner asked for that (`BrowseCard`).

**Consequences.** The agent proposed the list of ten mechanics. It is easy to change (one list, two translations). **Apply migration 0003 to the live D1 before you push the code that reads it** (`npm run cloudflare:setup` applies it). It only adds a column with a default, so the code that is live keeps working. Existing games have no mechanics until their GM edits them. When a GM edits a decided game, it still goes back to review.

## ADR-34: Game system tiles use the book covers of the publishers (2026-11-02)

**Context.** The system tiles showed the cover of the soonest listing of each system. A system without games had no cover, and the first listings made the page look uneven. The owner asked for the pictures on the game systems page of StartPlaying instead. They are the book covers of the publishers. [design.md](design.md) ruled them out earlier ("never publisher art"). The repository is public. We told the owner this. The owner chose to use them anyway.

**Decision.** `public/images/systems/` holds 143 pictures, one for each system (480 x 600 WebP). Most come from the page of StartPlaying. The rest are for editions that it does not list. We found them on publisher, shop and wiki pages.

`src/lib/system-covers.ts` maps each system name to its picture. It covers all 143 systems. No two systems share a picture. The owner supplied the 2024 D&D cover. The 3e and 3.5e Player's Handbook covers come from Open Library.

The home block and the systems page use these pictures. A system without a picture keeps the cover of its soonest listing. On `/systems/`, a system with no games but a picture is a picture tile. A system with neither is a compact card.

**Consequences.** The copyright stays with the publishers. [docs/art-credits.md](docs/art-credits.md) has the credit and the steps to delete a picture. The page is longer (about 9,600 px instead of 4,800), because nearly every system has a picture. The files add about 4 MB to the site. They load lazily as the visitor scrolls. We changed the rule of design.md to match.

## ADR-35: Genre tiles use the genre pictures of StartPlaying (2026-11-02)

**Context.** The genre tiles carried 40 public-domain engravings from Inside Out Library (the earlier choice of the owner, from the time of ADR-30). The system tiles moved to the pictures of StartPlaying (ADR-34). The owner then asked the genres to do the same, from https://startplaying.games/play/genres. These pictures are not public domain and have no licence for reuse. The owner decided on that risk for ADR-34, and the decision applies here.

**Decision.** For each genre, `public/images/genres/<key>.webp` now holds the picture that StartPlaying shows for the same genre. All 40 genres have one. Three keys have different names. No code changes: `genreCover` still points at the same files.

**Consequences.** The old engravings and their table of credits for each picture are gone from the working tree. They stay in git history. [docs/art-credits.md](docs/art-credits.md) describes the new source and how to delete a picture. The pictures of the site now have no licence in two places: the genres and the systems.

## ADR-36: Refinements after a study of style.ai.id, and Plus Jakarta Sans for reading text (2026-11-02)

**Context.** The owner asked for improvements from https://style.ai.id/ (a dark directory of design tools). Its look (a cinematic full-bleed hero, a dark default and motion) does not fit the minimal tavern. For this reason we took only its structure and habits. The owner picked these items:

- A search box on the systems page.
- Rows that scroll sideways on phones.
- A sticky header.
- Counts on the "view all" buttons.
- A second call to action in the hero.
- A note for missing systems.
- Ranked numerals on "Browse by system".
- Plus Jakarta Sans, the typeface of the reference, which a designer drew in Indonesia.

**Decision.** We built it as [design.md](design.md) describes:

- `TileSearch` on `/systems/`.
- `rail` tiles on the home page below 640 px.
- `header` is `sticky top-0`.
- The four "All {n} …" buttons read their counts from the lists.
- A line "Do you run games?" with the list button sits under the hero search.
- `systems.missing` and an optional link from `NEXT_PUBLIC_REPORT_URL`.
- `.rank` numerals (a fifth tavern touch, with its reason in design.md).

Plus Jakarta Sans (400 and 700) replaces Chivo as the body face in the site, the 404 page and the admin.

**Consequences.** Jakarta is a little wider than Chivo. We ran the audit script again. We fixed the one new finding, a Filter button of 42 px width, with a minimum width. The old ADRs that name Chivo are history. The header is sticky on phones too. This costs about 60 px of height there. The systems search runs only in the client. Without scripts, the page is the full list.

## ADR-37: Five motions, a filter sheet, a system picker, and the motion dial goes from 1 to 2 (2026-11-02)

**Context.** We ran an audit against Anti-Slop (R-01 to R-40) and the five reference sites motion.dev, transitions.dev, Uiverse, 21st.dev and feralui.dev/gradients. We could not read Uiverse, because Cloudflare blocked it. The record of the conversation holds the findings and the choice of the owner of all 13 proposals. The findings at code level were:

- R-39: reduced motion covered only the button press. It is now one global rule.
- R-05: the home page repeated one block four times.
- R-40: the system tiles loaded pictures of 480 px for tiles of 200 px.

**Decision.** MOTION is **2**, with five written motions (see [design.md](design.md)). The motions are:

- The phone filter sheet.
- The header that slides away and back.
- The list fade after a page change.
- The smooth `<details>`.
- The cover morph. It uses React `<ViewTransition>`. Next 16 supports it without configuration.

All of them are CSS or React built-ins. All of them stop under `prefers-reduced-motion`.

We added no animation library (Motion would cost 3 KB and more for nothing that this site needs). We copied no component of Uiverse or 21st.dev.

We also built these items:

- `BrowsePair` (styles and mechanics side by side).
- `npm run tiles` (copies `-sm.webp` of 360 x 450 for the 180 system and genre pictures, 41% fewer bytes, loaded by `smallCover`).
- `HeaderShell`.
- `FilterShell` (a native modal `<dialog>` on a phone).
- `SearchPicker` (ARIA combobox). It replaces the `<select>` of 141 options in the GM form. Later the same day, it also replaced the dropdowns for system, genre, play style and mechanic in the games filter.
- "Clear filters" inside the empty state.
- The `.grain` field for a listing without a picture. It is the one gradient and grain on the site. design.md has its R-01 reason.

**Consequences.** The header slides on phones. A person who lands in the middle of a page on a phone sees it only after a scroll up. The cover morph needs Chromium 125 or newer, or a recent Safari or Firefox. It does not animate elsewhere. After you add or change a system or genre picture, run `npm run tiles` (a unit test fails when a `-sm` copy is missing). R-33: we edited this batch with the edit tool of the editor, not with replacement scripts.

## ADR-38: A Game Master can add an Instagram profile (2026-11-02)

**Context.** The owner asked us to add the Instagram profile next to WhatsApp and Discord.

**Decision.** An optional field `instagram` on the profile (migration `0004_instagram.sql`, `ALTER TABLE profiles ADD COLUMN instagram`).

`cleanInstagram` in `src/lib/public-data.ts` cleans what the GM types. It runs on the server side of the form and again when the build runs. It accepts these inputs:

- A username: letters, digits, dots and underscores, 1 to 30 characters, with no leading, trailing or doubled dot. An `@` is optional.
- An `instagram.com` profile link.

The site keeps the plain lower-case username. It refuses anything else with `invalid_instagram`, including links to a post, a reel or explore.

The page builds the address itself (`https://www.instagram.com/<name>/`). For this reason a GM cannot put any other link on the site. The result is a button with the Instagram mark and the name. It opens in a new tab (`noopener noreferrer nofollow`). It appears on the GM page and in the contact box of the game page. The review pane of the admin shows it. It is not in the structured data, which stays free of contact details.

**Consequences.** **Apply the migration to the live D1 before you push this code** (`npm run cloudflare:setup`, which is safe to repeat). The new code writes the column on every profile save. An approved profile that a GM edits goes back to review, like any other change. The demo data gives Raka Pratama `raka.plays`.

## ADR-39: Search understands synonyms and short names (2026-11-02)

**Context.** The owner asked that any search box matches the names that people really type. Examples are "DnD" and "d&d" for Dungeons & Dragons 5.5e 2024, and "Science fiction" for Sci-fi.

**Decision.** `src/lib/search.ts` (pure and shared) holds three functions:

- `norm` (lower case, no accents).
- `searchText`. It returns the text plus a copy with "&" written as "and". It adds extra words from a list of about 110 patterns. The patterns come from community glossaries (RPGnet, Collabs Without Permission and forums). They cover abbreviations of D&D and other game systems, such as coc, vtm, pf2e, sr6, bitd, wfrp, l5r and ose. They also cover spellings of genres, styles and mechanics in English and Indonesian.
- `matchesWords`. Every typed word must be part of the text.

All four searches use it:

- The main box of the games list. It now also searches the genres, styles and mechanics of a game.
- The box of the systems page. The `data-name` of the tiles holds the extended text.
- The filter pickers (`SearchPicker`).

The search respects edition numbers. "dnd 2014" does not find the 2024 rules. "pf2e" does not find Pathfinder 1e.

**Consequences.** A new system with a common abbreviation is one line in `ALIASES`. Nothing else changes. There is no fuzzy matching, so a misspelling still finds nothing. The extra words make the HTML of the systems page a little larger (a few KB).

**Amendment (2026-11-02, same day).** We extended the list from community sources. The sources are the "Game title abbreviations" wiki of RPGnet and its forum threads. They also include the acronym index of Collabs Without Permission and the terms page of StartPlaying. The new entries are:

- Mothership "mosh".
- Mörk Borg and Mythic Bastionland "mb".
- Chronicles of Darkness "cofd" and "nwod", and old World of Darkness "owod".
- "v5", "w5", "h5", "ctl", "myz", "tftl", "dg", "t2k", "ct", "mgt2e", "ex3e", "mh2e", "totv", "fu", "a5e", "ptu", "fae", "sf2e", "wfrp4e", "w&g", "wng", "l5r5e" and "mm3e".
- Spellings of genres, styles and mechanics: cosmic and lovecraftian for eldritch horror, fudge for Fate dice, cards, spy and wholesome.

The main search of the games list also reads the format and the place of a game, so "oneshot", "irl" and "virtual" work.

We found no source for NSR (nobody defines it). We know the definitions of SWADE and T2K from the systems list itself. We found no Indonesian community glossary of abbreviations. The Indonesian entries (horor, fiksi ilmiah, pasca-kiamat and misteri) come from our own translations.

## ADR-40: Decisions publish themselves, and the admin page shows where the site is (2026-11-03)

**Context.** The owner found the admin page not real-time. After an approval, the page showed "waiting to go live" and offered "Publish now". The build waited up to 2 minutes (the old gap) and up to 10 minutes for the timer. The page looked at the queue only one time a minute.

**Decision.** The gap between two builds is 30 s (`MIN_GAP_MS`). The timers Worker ticks every minute. A decision therefore builds at once when the last build is older than 30 s. Otherwise it builds at the next tick.

The admin page polls the queue every 5 s while the site is waiting or building. It polls every 20 s otherwise, and when the tab comes back into view. One status line (`publishState`: waiting, updating, live) replaces the big "Live site" card. "Publish now" stays as a small button for impatience.

New submissions need no build, because they are not public. They show in the queue at the next poll. We tightened the layout of the page: tabs and status on one row, and the empty "pick an item" card as a slim hint.

**Consequences.** The free plan of Cloudflare Pages allows about 500 builds a month. A session of many separate decisions that are more than 30 s apart makes one build for each decision. Bulk approval and quick consecutive clicks still coalesce. If the limit is ever reached, raise `MIN_GAP_MS`. **The new tick needs `npm run cron:deploy`**, because the schedule of the Worker is in cron/wrangler.toml. Until then, the old 10-minute tick applies. The timers Worker makes 1,440 calls a day to the backend. This is well inside the free plan.

## ADR-41: Security audit fixes, and the sign-in link asks before it signs in (2026-11-03)

**Context.** The owner asked for a deep audit with the security-audit skill of Cloudflare, and for a fix of everything that it found. 20 leads survived independent verification. All of them are `needs_validation`, because the Windows host has no OS sandbox and nothing ran. [docs/security-audit.md](docs/security-audit.md) is the report.

**Decision.** We fixed these items in code. Each has a regression test in `tests/unit/security-audit.test.ts`:

- The rate limiter is one atomic statement and checks the IP of the caller first.
- Sign-in emails have their own cap of 60 a day.
- `/me` hides admin notes.
- Merges refuse admin accounts, follow chains and email the person who receives the merge.
- Only the owner deletes admins.
- An approval applies only to the version that the admin saw.
- A deletion of an account also deletes the merged-in addresses and blanks the activity log.
- The backend deletes replaced pictures, and a daily sweep deletes unused ones.
- A profile has at most 30 open games.
- Migration 0005 adds indexes on the picture keys.

The emailed link has no tie to the browser that asked. A tie would break the case where a person asks on a laptop and opens the link on a phone. Instead, the account page asks the backend whose link it is (`POST /login/peek`, which does not use up the link). It shows "Sign in as <address>?" and signs in only on a click. A link that a stranger sent cannot sign a browser into their account silently.

We moved the Apps Script web app to a new deployment with a new mail secret. The old ids were in a public test file (see docs/security-audit.md).

**Consequences.** The system caps sign-ins at 60 emails a day for all people. A flood can block sign-ins for a day. It no longer starves decision emails. Keep Turnstile on. **Apply migration 0005 to the live D1 before or with the push** (`npm run cloudflare:setup`, which only adds indexes and is safe in either order).

The audit run is `complete`: 61 agent invocations, two clean coverage critics and every record verified two times. Nothing ran. All 20 leads are therefore `needs_validation`. Their regression tests are in `tests/unit/security-audit.test.ts`. The production build now also refuses to publish demo data on Cloudflare.

## ADR-42: Hardening after the audit: key in a header, Turnstile fails closed, pinned tools, and the CSP keeps inline scripts (2026-11-03)

**Context.** The audit left five hardening notes that are not findings:

- The build key travelled in the query string of `/api/cron`, `/api/health`, `/api/public` and `/api/img`. It ends up in access logs.
- The backend skipped Turnstile when its secret was empty.
- GitHub Actions had pins by tag.
- `npx wrangler@4` had no pin.
- The CSP allows inline scripts.

**Decision.**

- The backend reads the build key from `Authorization: Bearer <key>` (`hasBuildKey` in worker/src/handler.ts). The timers Worker and `scripts/build-data.mjs` send it that way. The `?key=` form worked for one release. We update the build and the timers one after the other. We deployed them in that order on 2026-11-03. Then we deleted the form.
- On the https site, a missing `TURNSTILE_SECRET` now refuses sign-in requests (`requireTurnstile`). `/api/health` reports `turnstileConfigured`.
- We pin the three Actions to commit SHAs (Dependabot keeps them current). We pin wrangler to 4.156.2.
- **We do not change the CSP.** The static export of Next writes inline scripts into every page (the theme script and the data of each page). Their hashes differ on every page and every build. The `_headers` file of Cloudflare Pages takes at most 100 rules of 2,000 characters, so a hash list cannot fit there. A nonce needs a server that renders each page.

Other facts limit the risk. React escapes everything that it renders. The only raw HTML sinks are constants and the JSON-LD (escaped for `<`). The audit found no way to inject script.

**Consequences.** A `?key=` in the address now gets the answer 403. Anyone who calls the API by hand must use the header (docs/runbook.md shows it). Review the CSP if the site ever moves to server rendering.

## ADR-43: Unslop audit: lighter type, tabular figures, a playbill in the home hero (2026-11-03)

**Context.** The owner asked us to unslop the site with the unslop skill (Damir Sokolovsky, CC BY 4.0). The audit found light slop only (docs/unslop-audit.md). It found no gradients, glows, emoji, hype or looping motion. It found these problems: weight 700 on 215 text nodes, digits that did not line up, and a home hero with text only.

**Decision.**

- Weights: 400 for text and 500 for facts, values, links and buttons. 600 only for the filled primary button, the "full" tag and the headings of the app screens. Never 700.
- Plus Jakarta Sans loads as a variable font. Before, it loaded in 400 and 700 only, so 500 would have fallen back to 400.
- `body` has `font-variant-numeric: tabular-nums`.
- The home hero shows the soonest listing beside the headline as a real playbill. That listing leaves the lists below it.

We rejected two items after a check. The first was a cover fallback. It was a mistake of the audit. The empty slots were lazy images in a screenshot. A game without a cover already shows a designed poster. The second was a merge of font sizes. They are fluid tokens, not duplicates.

**Consequences.** One variable font file replaces the two static files. It has about 27 KB for the Latin subset. The browser loads only the subsets that a page needs. Bold is gone. Emphasis inside prose must come from color or size. The hero is taller on desktop only when a listing exists. The live site has none yet, so it looks as before until the first approval.

## ADR-44: Reviewers receive an email about new submissions, and GitHub Actions runs an uptime check (2026-11-04)

**Context.** A profile or game of a Game Master waited until an admin happened to open the admin page. Only backup failures emailed the owner. Nothing noticed when the site was down.

**Decision.** Saving a changed profile or game emails the owner and every admin. The email says "To review: title" (in English and Indonesian). It has no personal details and a link to the admin page. The backend sends it after it sends the response, so a slow relay never delays the save (`notifyReviewers` in worker/src/watch.ts).

- The limit is one notice for each account in one hour and 20 a day in all. These notices share the 90 emails a day of the relay with sign-ins (capped at 60) and decisions.
- A mail failure never breaks the save.

The uptime check is `.github/workflows/uptime.yml`. Every 15 minutes it asks for the home page (200). It also asks for a picture key that cannot exist. The answer must be a clean JSON 404. This needs the backend and a D1 lookup. When a run fails, GitHub emails the owner of the repository. The check needs no external account.

**Consequences.** The daily quota of the relay has one more user. At 20 notices a day, the worst case leaves 10 emails for decisions and alerts. The limit for each hour is the first one that bites. GitHub schedules are best effort. GitHub switches them off after 60 days without repository activity. A short outage can pass unseen. The monitor needs a look after a long quiet spell. A monitor of a third party (free tiers exist) would be faster, at the cost of an account.

**ADR-46 changes this.** The cap of 20 counted notices. Each notice is one email for each recipient. The cap now counts emails.

## ADR-45: A merge needs the answer of the person who receives it (2026-11-04)

**Context.** The security audit lead `worker.admin.merge-redirects-signin-without-proof` had only a mitigation. One click of an admin made the email of the duplicate sign in as the other account. The only evidence for "same person" was a WhatsApp number that any Game Master can copy from the public page. The owner decided that the target account must agree.

**Decision.**

- The `merge` action of the admin now only records a request (`merge_requests`, migration 0006). It emails the address of the target and names the address that the merge would link.
- The merge runs in `respondMerge` when the signed-in owner of the target account accepts on their account page (`POST /merge/respond`). Any other session receives 404.
- Requests lapse after 7 days. A new ask replaces the open request (two asks a day for each target).
- The backend still refuses owner and admin accounts. Deleting a profile deletes its requests.
- We deleted the old notice about the merge. The person agreed first.

**Consequences.** A merge needs two people instead of one click. The person who keeps the account must be able to sign in. A stranger who copies a number can no longer take over an account through a mistake of an admin. One residual risk remains: a person accepts a request for an address that they do not know. **Apply migration 0006 to the live D1 before the code ships** (`npm run cloudflare:setup`).

## ADR-46: We check publishing against the site, calls stay inside the free-plan query limit, and the notice budget counts emails (2026-11-05)

**Context.** A design review of the whole system had four read-only passes. We checked the claims against the code and the limits page of Cloudflare. The review found these problems, among others:

1. The backend cleared the "dirty" mark of a change when Cloudflare accepted the build hook. It did not wait for a successful build. A failed, refused or capped build left the site stale until the daily build. Nobody got a message. Nothing monitored freshness.
2. The free plan of Cloudflare allows 50 database queries for each request. Bulk approval (up to 50 records, about 4 queries each) exceeded it. Deleting a Game Master with many games also exceeded it. The tests (SQLite) could not notice this.
3. ADR-44 capped review *notices* at 20 a day. Each notice is one email for each recipient. With four admins, that is 100 emails against the 90 of the relay.

**Decision.**

- Every build writes `/build.json` (`generatedAt`, the time that the build read its data).
- `deployIfDue` keeps the mark until the `generatedAt` of the site is not older than the mark.
- When the build has not landed, `deployIfDue` sends it again after 10, 20, 40 and 60 minutes. It restores the claim when Cloudflare refuses the hook itself. After three sends it records `deploy_failed_since`. `/api/health` shows it. The owner receives an email after half an hour, at most once a day.
- The mark is strictly later than the previous mark and the last send (`markDirty`). A build that we sent for one change is never taken for the next change.
- The daily build receives a mark like a change, so it receives the same check. It runs first. Each later step has its own try/catch.
- The uptime workflow fails when `build.json` is more than 36 hours old.
- A review call decides at most 5 records with one read and one batch. The admin page sends turns of 5. The call reports `mailFailed`, which the admin sees.
- Deleting an account and accepting a merge are one batch each.
- The daily job deletes 2 accounts and warns 8 accounts in each run.
- `NOTICE_MAILS_PER_DAY` (20) counts emails, the owner first.

**Consequences.** "Waiting" in the banner of the admin now means that the site really lacks the change. The backend treats a site that is older than `build.json` as built 15 minutes after its hook. These items from the review are still open, in this order:

1. Mail deliverability, and a reserved budget for each kind of mail.
2. Edits that take a live listing offline, and the approval of a game whose Game Master is pending.
3. The cap of 500 builds a month with no governor, and the ceiling of 20,000 files (the pages of ended listings).
4. The hybrid of a static shell and a cached data endpoint.

## ADR-47: Each kind of mail has its own share of the day, a digest replaces an email for every save, and Reply-To is optional (2026-11-05)

**Context.** The design review found these problems:

- The 90 emails a day of the relay were one pool with partial caps: sign-ins 60, notices 20, and decisions and alerts with no limit. A flood of one kind could stop another kind.
- A decision email that failed was silent.
- Review notices were one email for each save and for each admin.
- Replies went to the personal Gmail that sends the email.

**Decision.**

- `MAIL_BUDGET` splits the 90 by kind over a rolling 24 hours: sign-in 40, decision 20, notice 20 and system 10.
- `budgetedMailer` (outermost in `logged`, under the recording mailer) throws `mail_budget_<kind>` when a kind used its share. Sign-ins keep their check at the door (auth.ts).
- A decision email that does not go out comes back as `mailFailed`. The admin sees it.
- Review notices for each save are gone. `digestReviewers` (on the one-minute tick) sends one digest to the owner and each admin. It sends it when a burst of submissions was quiet for 10 minutes, at most every 3 hours. It sends a reminder (at most daily) when something waited 3 days.
- `MAIL_REPLY_TO` (optional) goes to the relay. The relay sets it on the email when it is a well-formed address.

**Consequences.** A sign-in flood can use 40 emails, not 60. It cannot touch decisions or alerts. The backend marks the digest as sent before it sends it. A dead relay therefore costs one digest, not one every minute. The reminder after three days covers it. Each email also costs two database statements for its budget check. For this reason a review call decides at most 5 records (the 8 of ADR-46 became 5). To make Reply-To work, deploy the relay script again (`npm run script:deploy`, a production action). An old script ignores the field.

We did not do these items:

- Delivery to Outlook and Yahoo is still untested (docs/runbook.md says how).
- Decision and merge emails are still English first.
- The sign-in link is still English-path only.

## ADR-48: Publish first: no approval in front of a listing, live data between builds, the phone number on a tap (2026-11-05)

**Context.** Every listing waited for an admin. Every approval waited for a site build (1 to 4 minutes, 500 a month on the free plan). The owner decided that admins must not be a bottleneck. Game Masters add their sessions and profile themselves, and they go live. Discovery must be near real time. Phone numbers must not be there for a scraper to collect.

**Decision.**

1. **Publish first.** A saved profile or game is live at once (status `approved`).
   - Only wording that often means a scam holds it back as `pending` (`src/lib/scam-signals.ts`, the same list that the admin page used for its "look closer" notes). A clean edit of something that only the checks held releases it again.
   - An admin can hide any listing (`rejected`, with a reason). When a Game Master edits a hidden listing, it goes in the held list. It never comes back by itself.
   - A profile can add 10 games a day and have 30 open games.
   - The database keeps the status words. The screens say Live, Held and Hidden.
2. **Reports.** A visitor can report a game or a profile (`POST /api/report`). The limit is 6 an hour for each address and one report for each address and listing. The backend stores a hash of the address.
   - The third different reporter in two weeks holds the listing for a look. A decision of an admin on it clears its reports.
   - Three strangers can therefore hide a listing. The held list is where an admin undoes that. The activity log gives the reason for the hold.
3. **Live data.** `GET /api/live` is the public data (no key, no phone numbers). The Pages Function keeps it in the edge cache of Cloudflare for about 20 seconds.
   - The games list and the game and Game Master pages ask for it on load and every minute (`src/lib/live.ts`, `components/use-live.ts`). They show what it says: new games, changed seats, price or words, and a game that ended.
   - The pictures that the build already cropped keep their file while they are the current ones. The page reads a new picture from `/api/img`. The cache keeps public pictures without an end date. A replaced picture receives a new key.
   - The static pages stay as the first paint, for search engines and for link previews.
4. **A listing that the build never saw** has no page. Its address is a 404. The page of the 404 sends `/en/games/<slug>/` and `/en/gm/<slug>/` to `/en/view/?g=<slug>` (or `?m=`). That page loads the listing from the live data and puts the real address back in the address bar. (A `_redirects` rewrite would override the pages that do exist.) For about ten minutes, a link preview of such a page shows the title of the 404.
5. **Builds** now only refresh the static copy. An ordinary change waits up to 2 hours. A listing that just went live asks for a build within 10 minutes (at most 12 such builds a day). Its page and sitemap entry then arrive soon. The daily build stays.
6. **The phone number is not in the public data, the HTML or the build.** A tap on WhatsApp asks `POST /api/contact` for the number of that one Game Master. The limit is 30 an hour for each address and 600 an hour in all, for live profiles only. The chat opens when the number arrives. The tab opens inside the tap, so phones allow it. Discord and Instagram names stay public.

**Consequences.** Nothing waits for a person. The work moves to the held list, the reports and the activity log. There is no pre-moderation of pictures or wording beyond the scam list. The terms to tell Game Masters are: "you are responsible for what you post. An admin looks at anything that people report or that is hidden". A scraper must tap and receives a few numbers at a time for each address. A botnet is not stopped.

*(Update: the home page, the four all-of-them pages and the Game Master list now follow the live data too: ADR-50.)*

**Apply migration 0007 (the reports table) to the live D1 before you push this code** (`npm run cloudflare:setup`). It only adds a table.

This decision supersedes the review flow of ADR-5 and the build-per-change rule of ADR-26 and ADR-46 where they say otherwise. We tried the draft idea (a change that waits beside the approved version) and dropped it, because nothing waits any more.

## ADR-49: A game says what a player needs to know before asking for a seat (2026-11-05)

**Context.** A review of StartPlaying (startplaying.games, a marketplace with paid booking) showed what a visitor reads before a commitment:

- How long a session is.
- Whether the game provides characters.
- What to bring.
- Which safety tools the game uses.
- Content warnings.
- When someone last touched the listing.
- How long the Game Master is on the site.

StartPlaying requires content warnings and safety tools on every game. It offers quick filters such as "play today" and "new". It gives Game Masters concrete advice for listings. Quest Board takes no bookings or money, so none of its payment, review or fee machinery applies.

**Decision.**

1. **New game fields:**
   - `sessionHours` (1 to 12, or 0 for "not said").
   - `characters` (ready-made, bring your own, or made at the table).
   - `needs` (microphone, camera, Discord, virtual tabletop account, dice and rulebook).
   - `safetyKeys` (X-Card, Lines & Veils, Session 0, Script Change, Stars & Wishes and Open Door).
2. The server now **requires** an answer on the warnings (written warnings, or the box "no content warnings". Written warnings win). It also requires an answer on safety tools (at least one picked, or the free-text notes filled in). Session length and characters stay optional, so they do not block a Game Master.
3. The game page shows the session length among the facts. It shows a "what to expect" block, the safety tools as chips, "last updated" beside "listed until", and a short FAQ. The FAQ covers: no payment here, how to join, how to judge a Game Master and, for in-person games, how to meet safely. The page of the Game Master shows "member since" and "games listed". The site knows both without reviews.
4. The games list has two quick filters. "This weekend" means the coming Saturday and Sunday in Jakarta time. "New this week" means listed in the last 7 days. The address holds them as `?weekend=1` and `?new=1`.
5. The game form shows hints while something that would help a player is missing (`src/lib/listing-tips.ts`). The hints cover these cases:
   - A short description.
   - No cover.
   - Characters not said.
   - Nothing to bring for an online game.
   - A campaign with no schedule.
   - No genre.

   The hints never block saving.

**Consequences.** **Apply migration 0008 to the live D1 before you push this code** (`npm run cloudflare:setup`). It adds five columns with defaults, so the live code keeps working. Somebody could save a game before this change. The live site has none yet. The next edit of that game must answer the two required questions.

We did not copy "Few seats left". Without bookings, the site does not know how many seats remain. We also left out reviews, instant booking, follow, response-time stats and the kids' programme. The reason is the same: no bookings, no money and no vetting. These ideas from that review are open: a learn-to-play quiz, landing pages for each system and area, recurring dates, add to calendar and share.

## ADR-50: Every page that lists games follows the live data, and a game page offers add to calendar and share (2026-11-05)

**Context.** After ADR-48, the games list and the game and Game Master pages followed the live data. These pages still showed what the last build knew. That is up to 2 hours old, or 10 minutes after a new listing. The pages are the home page, the systems, genres, styles and mechanics pages, and the Game Master list. A new game was on the list. It was missing from "Starting soon" on the home page and from every count. Dates also had to read the same in the build and in every browser. The reason is that those pages now hydrate in the browser.

**Decision.**

1. The server page keeps its heading, text and structured data and writes the first paint. A client component does the data-driven part (`components/live-pages.tsx`: `HomeSections`, `LiveBrowse`, `GmList`). It starts from the data of the build. When the live data arrives, it computes the same lists again with the same pure functions (`lib/home.ts` and the tile functions in `lib/games.ts`). Pages pass the own small model of the build (not every game). They also pass the pictures that the build already cropped (`coverRefs`, `photoRefs`), so the pages keep them while they are current.
2. `lib/format.ts` writes dates and prices by hand (set zone offsets and name tables) instead of Intl. The build and every browser then produce the same text. A React hydration error on WebKit under Linux showed that ICU differences between engines exist.
3. A game page offers **Add to calendar**, **Share on WhatsApp** and **Copy link**.
   - Add to calendar is a `.ics` that the browser makes (`lib/ics.ts`). It needs no account and sends nothing anywhere.
   - Share on WhatsApp puts the page address of the game in the message. It never puts in a phone number.

**Consequences.** What a visitor sees of the board is at most about one minute old on every page that lists games, with no build. Builds still refresh the static copy for search engines and link previews (ADR-48). The data of the home page now carries a small model and a list of cover references (a few hundred bytes for each game). This is fine for the size of the board. Review it if the board grows past a few hundred games. The .ics holds one session (the first). We do not model recurring dates.

## ADR-51: A game can repeat, players see the next session, and one press extends the listing (2026-11-05) *(ADR-52 replaced it the same day)*

**Context.** A campaign meets every week or two. A listing had one date and ran out a day after it, or on a date that the Game Master had to change by hand. The date on the page went stale. The weekend filter and "Starting soon" were wrong for campaigns. A running campaign vanished without a warning.

**Decision.**

1. A game has `repeat_days`: 0 (a single session) or 7, 14 or 28. The form offers "every week", "every 2 weeks" and "every 4 weeks". `starts_at` stays the first session.
2. `nextSession()` (`src/lib/repeat.ts`) gives the first session at or after now. The **public data shows that next session as `startsAt`**. `buildPublic` computes it from the clock of the request. It also gives `repeatDays`. Every list, the weekend filter, "Starting soon", the calendar file and the structured data then use it without knowledge of repeats. The zones of Indonesia have no daylight saving, so 7 days later is the same wall-clock time.
3. A repeating game with no "keep until" date stays listed 90 days after its first session. A game is live only while it has a session before its listing runs out. When the game has no session left, it becomes a "no longer listed" page like any ended game.
4. `POST /api/games/:id/extend` (the owner, repeating games only) keeps the game listed 30 days longer. It counts from today when the listing already ran out, which brings it back. The backend asks for a quick build, as for any listing that goes live. The account page offers **Extend 30 days** when 14 days or less remain.
5. The one-minute timer (`nudgeExpiring`) emails the Game Master one time, three days before a repeating listing runs out. The email has the link to the account page (budget of the mail kind "notice"). The backend notes that it sent the email before it sends it. Extend clears the note, so the next run-out has a warning too.
6. The calendar file of a repeating game is one series (`RRULE:FREQ=WEEKLY;INTERVAL=n;UNTIL=<end of the listing>`).
7. The own list of the Game Master shows the next session and "listed until".

**Consequences.** **Apply migration 0009 (`repeat_days`, `nudged_at`) before the code that uses it.** It only adds two columns with defaults. The admin page still shows the first session of a game, because it reviews the record, not the listing.

A game whose next session falls after the end of its listing is hidden, even when the end of the listing is still ahead. This is deliberate. A player has nothing left to come to.

We do not model months (every 4 weeks is not "the first Saturday"). We do not model skipped weeks or one-off exceptions. The Game Master edits the game or writes the exception in the schedule note.

## ADR-52: Games on request, several places, up to five genres, a step-by-step game form, and a quieter home page (2026-11-05)

**Context.** The owner looked at the live pages and asked for these items:

- A smaller, centered "no games" message.
- Browse doors like the round category marks of StartPlaying, without a copy of the artwork of anyone.
- An easier, centered "add a game" form.
- Up to five genres.
- Games that run **on demand** instead of on a weekly schedule.
- More than one place for each game, and a longer list of places.

**Decision.**

1. **On request** replaces the weekly, 2-week and 4-week repeat of ADR-51. A game can have no set date (`on_demand`, migration 0010).
   - Players see "On request" (cards, lists, the game page, the own list of the Game Master and the admin page). The message to the Game Master asks when the game could happen. There is no calendar file and no schema.org Event, because an Event needs a date.
   - The listing stays 90 days from the day when the GM saved it. A new save keeps its dates. **Extend 30 days** and the one warning email three days before (from ADR-51) now apply to games on request only.
   - The list sorts games on request after every dated game. "Starting soon" and "This weekend" leave them out. A new **On request** chip (`?request=1`) shows only them.
   - `repeat_days` stays in the table at 0. Nothing reads it any more.
2. **Places.** The list has the five parts of Jakarta (Pusat, Utara, Barat, Selatan, Timur) plus Bogor, Depok, Tangerang, Tangerang Selatan and Bekasi. An in-person game picks one or more places (`cities` JSON, migration 0010). `city` keeps the first place for everything that reads one place. The site still accepts and shows an older "Jakarta". The profile keeps one home city from the same list.
3. **Genres.** Up to five (`MAX_GENRES`). Play styles and mechanics stay at three.
4. **The game form is a wizard** (`components/account/game-form.tsx`). It has five steps: the game, when and where, players, safety, and picture and review. It has a step bar, Back on the left and Next or Save on the right, centered at 42 rem.
   - Next checks the step that it leaves (`lib/game-steps.ts`, with the own error codes of the server, so the messages are the same).
   - Save checks all steps. An error that the server returns opens the step that it belongs to.
   - The last step shows the main answers with an Edit link for each.
   - Large tap-to-pick pills replace dropdowns (`components/account/choices.tsx`: real radio buttons and checkboxes under an invisible full-size input, 44 px tall). They serve format, date-or-request, time zone, place, language, level, session length and characters. Genres, places, safety tools and what to bring are chips.
5. **Home.** The "no games" message sits in the center. It uses the body size and has no rule through it. The four ways in (systems, genres, play styles, mechanics) are round Phosphor duotone marks (MIT) in the accent on a soft disc, with their counts. They replace four large pictures in four styles.

**Consequences.** **Apply migration 0010 before the code that uses it.** It adds two columns with defaults. The live site had no games, so nothing needed a conversion. We do not model a month-style repeat ("the first Saturday"). A campaign has its first date (and the schedule note says the rest) or it is on request. Picking places uses a list, not a map. Someone who plays in Cibubur picks Bogor, Depok or Jakarta Timur. The browser tests changed with the form. They now step through it. The step bar lets a Game Master jump to any step, so an edit of one answer of a long listing takes two clicks.

## ADR-53: The game form uses the own language of the site and sits beside the notice that it makes (2026-11-06)

**Context.** The owner found that the step-by-step form of ADR-52 still looked generated. We measured it against design.md. The form broke these rules:

- It used round pills. The tags of the site are small rectangles (R-11).
- The accent filled every chosen answer. The site has one accent, for the main action.
- It had check icons beside labels. The rule says "nothing is drawn".
- It had a generic segmented progress bar with "Step 1 of 5".
- It used boxed panels "Make it stronger" and "Check before you save".
- Every summary row had an Edit button.
- It used the raw "Choose File" field of the browser.

**Decision.**

1. Answers are a radio button or a tick box with its label, like a printed form.
   - Answers of one-of-a-few type sit in small hairline rectangles (radius 4 px). The chosen answer gets an ink border and a light tint (`Choice`).
   - Lists (genres, places, safety tools and what to bring) are plain tick lists in columns (`Ticks`).
   - The browser draws the controls, in the accent. There are no icons.
2. The five steps are a row of numbered links, styled like the masthead. The current step sits on a tinted rectangle. On a phone, the form shows "Step n of 5" and the heading of the step.
3. **The notice itself sits beside the form.** It is the same `GameCard` that the board uses, with its nail. It updates while the Game Master types, and shows the picture that the GM just chose. It shows "Date to come" until there is a date. On a phone, it comes at the last step, above the answers. Under it, "Would help players" lists what is still missing, as plain text.
4. The last step ("Picture and check") shows the answers in four parts, each with one "Change" link. Then it shows the promise and **Post the game** (an edit says **Save changes**). Next names where it leads ("Next: When and where"). Cancel sits at the top with the title of the form.
5. The picture field is a plain "Choose a picture" button over the real file field.

**Consequences.** The form follows the same rules as every other page (design.md). A Game Master sees the result instead of imagining it. The browser tests changed with the button names. The preview does not show a picture that the site already stores for an existing game, because it is private until the game is live. It shows a picture that the GM just chose.

## ADR-54: The account page around the game form uses the same language (2026-11-06)

**Context.** After ADR-53, the game form had a centered layout and the look of the rest of the site. The page around it did not. It had these problems:

- Everything hugged the left edge.
- The profile was a name and a city under a heading as big as the page heading.
- "Add a game" sat under the last game.
- Every row carried a green "Live" chip.
- No row led to its listing.
- The GM typed systems in a comma-separated list.
- The area was a dropdown with an empty first entry.
- The WhatsApp number showed as stored ("6281355550009").
- Deleting the account was a boxed panel.

**Decision.**

1. The page is one centered column. It has the width of the game form (64 rem), and its title has the same width.
2. After sign-in, the games are the main column. "Your games" has **Add a game** beside it. Then come rows like the index rows of the board:
   - A small cover with the "Full" label of the board on its corner.
   - The title and "system · when · places".
   - The status as quiet text at the edge of the row. "Live" is grey. "Held for a look" uses plain words. "Hidden by an admin" uses the danger color.
   - The actions under the row.

   The title of a live game opens its page. A game without a picture says "No picture".
3. Beside the games, the page shows the profile as the Game Masters list shows it (`GmCard`). The card links to the live page once the profile is live. The page also shows the status and the ways that players reach the Game Master. It writes the number as "0813-5555-0009" (`formatPhone`). It has **Edit profile**. On a phone, the profile comes after the games.
4. When the GM edits the profile or a game, that one form takes the place of the page and starts at the top. Cancel or saving brings the page back with its message.
5. The profile form follows ADR-53:
   - A header with Cancel and two parts ("About you" and "How players reach you").
   - The area as radio buttons in columns.
   - Systems that the GM adds from the search of the game form and keeps as a tick list. The limit is 10 (`MAX_GM_SYSTEMS`). Other lets a Game Master type one.
   - Beside the form, the card that the list will show. It changes while the GM types. On a phone, the card sits between the questions and the agreement with **Save profile**.
6. Deleting the account is a plain closing section under a hairline.
7. A stored picture shows in the preview of either form once its listing is live, because it is public then. Before that it stays private, as before.

**Consequences.** The page reads like the rest of the site, and the main action is at the top. The server changes only in the shared limit on systems. The browser tests pick the area as a radio button and look for the new first-visit lead. docs/indonesian-review.md lists the new Indonesian strings.

## ADR-55: The nightly backup holds every table that matters, and one tested script restores it (2026-11-06)

**Context.** The nightly backup (JSON of the tables plus two CSV files, 14 days in R2) existed before merge requests (0006) and reports (0007). It left both out. A restore meant a load of rows by hand with `wrangler d1 execute`. D1 checks foreign keys, and an account can point at an account that the backup stores after it (`merged_into`). A hand-made load in table order can therefore fail halfway.

**Decision.**

1. `TABLES` in `worker/src/backup.ts` now holds accounts, profiles, games, admins, activity, merge requests and reports. `NOT_BACKED_UP` names the four tables that we leave out and gives the reason: sign-in links, sessions, rate limits and the own state of the backend. A unit test reads every `CREATE TABLE` in the migrations. It fails if a table is in neither list.
2. `restoreSql` turns a backup into one INSERT for each row. It uses the own column names of the backup, quoted. It runs under `PRAGMA defer_foreign_keys = true`. D1 runs a file as one transaction, so it checks references at the end. `restoreSql` refuses a column name that is not a plain name. `npm run restore:sql -- <file>` writes the SQL next to a downloaded backup.
3. A unit test fills every table through the API (a forward-pointing merged account included). It takes the nightly backup, loads the SQL into a fresh database with the migrations and compares every table. Without the deferral, it fails with "FOREIGN KEY constraint failed", as D1 would.
4. The runbook puts D1 Time Travel first for mistakes in the last 7 days (free plan). It puts the backup with the script second, for anything older or for a lost database.

**Consequences.** A restore is a download, one command and one `wrangler d1 execute`. We know that it works. The backups still live in the same Cloudflare account as the database. A copy outside that account is the choice of the owner, and we did not set it up. Restores stay a production action. Never run one without the owner.

## ADR-56: Landing pages for systems and areas, a beginner quiz, and a smaller cover for phone rows (2026-11-06)

**Context.** People look for a game board by a search for what they want ("Cairn games in Depok"). A filter on the games list is not a page that a search engine can list. The site also had no way in for a person who is new to the hobby and does not know the name of a system. The phone lists loaded the cover of 480 x 600. It has 39 KB on average, which we measured on the 40 publisher covers. The page draws it only 80 to 96 px wide.

**Decision.**

1. `/<lang>/systems/<slug>/` and `/<lang>/areas/<slug>/` give one page for each system of the curated list (`systems.ts`) and for each fixed area (`areas.ts`). A page exists only when the site has a game for it when the build runs (`src/lib/landing.ts`).
   - Each page shows its games as the cards of the board. It gives a way on to every game with the filters. It links to the other pages of its kind.
   - Each page has its own title, description, canonical and language alternates, a breadcrumb and a list as structured data. It is in the sitemap.
   - These cases have no page: a system with no game, a system that a Game Master typed in, and the old "Jakarta" or "Online only". A typed-in name must never become a page title.
   - The first build of a new site writes one placeholder page that shows "not found", as the game route does.
   - A page is as fresh as the last build. A build follows a new listing within minutes. The daily build drops ended games.
   - The tiles on the systems page still lead to the filtered list. The sitemap and the pages themselves lead to the landing pages.
2. `/<lang>/find-a-game/` has five questions on one page: played before, story, play style, online or in person, and one evening or a long story.
   - Each question starts on its default answer. "No, I am new" is the default of the first question. It asks for beginner-friendly games. The open answer is the default for the rest.
   - The games that fit sit under the questions and follow the live data. A link to the games list carries the answers as filters. A new person gets the beginner-friendly games.
   - The beginner block on the home page and How it works link to the quiz.
3. The build also writes `<id>-xs.webp` (240 x 300, about 14 KB) for each listing cover. The phone list rows use it (`rowCover`). A picture that comes straight from the backend before the next build has one size, as before.
4. `Choice` and `Ticks` moved from the account folder to `src/components/choices.tsx`, because the quiz uses them too.

**Consequences.** A listing makes the page of its system and the page of its area appear at the next build. A phone list saves about 25 KB for each row (225 KB for a page of nine). docs/indonesian-review.md has the new Indonesian strings.

We did not add links from the system tiles to the landing pages. The existing tile test expects the filtered list. The area filter that was missing here came the same day (ADR-58).

## ADR-57: A signed-in Game Master sees who they are and a way to their account at the top of every page (2026-11-06)

**Context.** Nothing on the public pages told a Game Master that the browser held a session. The only way back to the account was the footer link or the sign-in address.

**Decision.** A thin bar above the masthead on every public page. It shows only while this browser holds a session. It does not show on the account and admin pages. They already say who has the session and have their own sign-out. The bar would repeat them.

The bar says "Signed in as" and then the name of the profile, or the address before a profile exists. It has **Your account** (`SignedInBar`). It sits outside the sticky header. For this reason the sticky panels of the account forms keep their place. The bar scrolls away.

The sign-in cookie is HttpOnly, so scripts cannot read it. After the server says who holds the session, the account page writes a note in the browser storage (`src/lib/signed-in.ts`). The note holds a name only, never a key. The account page clears the note on a 401, a sign-out or a deletion. The bar reads the note. It asks the server one time for each page load whether the note is still true. A session that ended clears the note.

A visitor without the note makes no request, so signed-out pages have no failed request. Where the browser blocks storage, the bar does not show.

**Consequences.** The bar appears after the page loads. The content of the page moves down by the height of the bar one time. The note can be stale for the time between the end of a session somewhere else and the next page load. The check on load updates it. The storage event follows the sign-in or sign-out in another tab.

## ADR-58: The games list can have a filter by area (2026-11-06)

**Context.** A game names the places where it runs (ADR-52). The area landing pages (ADR-56) list them. The games list could filter only by online or in person. A visitor could not narrow a list to Depok.

**Decision.** A filter `place` (address `?place=Depok`, read by `parseFilters`, written by `filtersToQuery`, counted in the active filters).

- A game matches when it is in person and names that area. `placesOf` in `src/lib/games.ts` decides this, and the landing pages use it too.
- An older game with one `city` counts as that one place.
- An online game that still names a city does not match.

The Filters panel has an **Area** dropdown next to Where. It offers only the areas that have a game, in the order that the forms list them. The link "See every game, with filters" on an area page leads to the list with that area as a filter. The area is not a text-search word on its own. A search for "depok" already matched the city text.

**Consequences.** People can share the address (`/en/games/?place=Depok`). The filter runs in the client like the others. It works on the static list and follows the live data. New Indonesian string: `games.place` = "Wilayah".

## ADR-59: Keyboard focus follows the views of the account page (2026-11-06)

**Context.** A keyboard walkthrough (a test that presses the keys) found these problems:

- When the user opened the profile form or the game form from the account page, focus went nowhere. The form replaced the button that the user pressed. Focus fell to the start of the document. A keyboard or screen-reader user had to tab back down.
- The Other system input in the profile form had the same problem. It vanished on Enter and focus was lost.
- The page scrolled to the top after the first action of any kind, even after "mark a game full".

**Decision.** The account page has four views: the profile form of the first visit, the page, the profile form and the form of a game.

- When one view replaces another, the page scrolls to the top. It moves focus to the first heading of the new view. The heading becomes focusable and has no outline, as the steps of the game form already did.
- An action that stays on the same view keeps focus where it is. It scrolls its message into view only when the message is off screen.
- The Other input returns focus to the system search on Enter, on the Add button and on Escape. Escape closes it without adding.

**Consequences.** Browser tests that use only the keyboard cover this:

- The tab order through the profile form.
- The arrow keys in the area list.
- The systems search with Enter.
- Other with Enter and Escape.
- Enter in a field that sends the form one time.
- The heading focus when each form opens.
- The arrow keys of the quiz.

## ADR-60: Genres are text cards, like play styles and mechanics, and we delete the StartPlaying pictures (2026-11-07)

**Context.** The genre tiles carried 40 pictures from the genres page of StartPlaying (ADR-35). We read the Terms of Service of StartPlaying (April 27, 2026). They show that the pictures have no licence for reuse:

- The content, pictures and graphics belong to StartPlaying or its licensors.
- Visitors get only a personal, non-commercial licence. It excludes derivative works and redistribution.
- The terms ban bots, crawlers and scrapers. A script downloaded the pictures on 2026-11-02.

The owner asked for the genres page to look like the styles and mechanics pages.

**Decision.** `/genres/` and the home block use the card layout (`variant="card"`). A card shows the name of the genre and the number of games. On the page, it also shows a short description of two sentences. We wrote the descriptions for this site in English and Indonesian (`genre.<key>.about`, `genreAboutKey`). A unit test checks that every genre, style and mechanic has a label and a description of 60 to 200 characters in both languages.

We delete `public/images/genres/` (80 files), `genreCover` and the genre part of `npm run tiles`.

We do not touch the system pictures (ADR-34). They carry the same kind of risk: publisher art from the systems page of StartPlaying. The owner has not decided about them.

**Consequences.** The genre pictures are gone from the working tree and from the next build. They stay in the git history of the public repository. A full deletion needs a rewrite of the history. We did not do this. The pages are lighter (about 1.5 MB of pictures fewer) and need no credits. docs/indonesian-review.md has forty new Indonesian descriptions for the review of the owner.

## ADR-62: No WhatsApp number verification, and the sign-in email is the only check (2026-11-16)

**Context.** We built ADR-61 on 2026-11-09. An admin marks the number of a Game Master as proven after the Game Master sends a code from that number. A report "this is not my number" was also part of it. The owner decided that the feature is not needed. No free way exists to test a number automatically. A manual check by an admin for every Game Master is not worth the work.

**Decision.** We revert ADR-61:

- No proof button.
- No admin action.
- No public note about proof of the number.
- No `NEXT_PUBLIC_VERIFY_WHATSAPP`.
- The report form is as before (three different people hold a listing).

Migration 0011 stays in the repository and in `scripts/cloudflare-setup.mjs`. Its column `profiles.verified_whatsapp` stays in the database, unused. The column is already in the live database and in the nightly backups. A restore names every column of a backup row.

**Consequences.** The number of a Game Master is what the GM types, as before ADR-61. These facts limit misuse:

- The number appears only on a tap, for one Game Master at a time, with a rate limit.
- Three reports hold a listing.
- The admin page flags profiles that share a number.

A person whose number somebody else lists has the report form and the deletion by an admin.
