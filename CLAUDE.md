# Quest Board TPK: agent guide

Quest Board is a free noticeboard for tabletop RPG games in Jabodetabek and online. **The Pandemonium Kollektive** (TPK) in Indonesia runs it. Players browse and contact the GM directly (WhatsApp, and optionally Discord and Instagram). There are **no bookings and no payments.** The default language is English. Bahasa Indonesia is at `/id/`. The site itself is a static export.

**Live since 2026-10-30 (ADR-25): Cloudflare Pages Functions + D1 + R2** in `worker/` and `functions/`. The backend has these functions:

- Accounts with an email link. One verified email is one account, one GM profile and many games.
- Self-service: edit, mark full and erase.
- Admin review and merge.
- Nightly backups.
- Automatic expiry of accounts that nobody used for two years.

A Worker in `cron/` runs the timers. Email goes through a small Apps Script mail relay (`apps-script/Code.gs`, ADR-26). The Google Forms + Sheet stack is gone (ADR-27). Do not bring it back. Read [docs/handoff.md](docs/handoff.md) for the open items.

Quest Board v1 came before this project. It had accounts, booking and payment tracking (repo `addin12/Quest-Board`, tag `v1.0-booking`). Do not bring the booking and payment features of v1 back.

## Read this before you work on…

| Task | Read |
|---|---|
| Where the project stands, gotchas, open items | [docs/handoff.md](docs/handoff.md) |
| The Anti-Slop audit: what we found, fixed and left | [docs/anti-slop-audit.md](docs/anti-slop-audit.md) |
| The backend (API, data, rules) | [docs/backend.md](docs/backend.md). To go live: [docs/cutover.md](docs/cutover.md) |
| How the parts fit | [docs/architecture.md](docs/architecture.md), then [DECISIONS.md](DECISIONS.md) for the reasons |
| How the site must look | [design.md](design.md): audience, minimal-tavern language, three dials, waivers |
| Operating the site and what to do when it breaks | [docs/runbook.md](docs/runbook.md) |
| What admins do | [docs/curation.md](docs/curation.md) |
| The mail relay | `apps-script/Code.gs` (and its tests: `tests/unit/mail-relay.test.ts`) |
| Next.js APIs | `node_modules/next/dist/docs/`. This Next.js version has breaking changes. Check there before you use an API from memory. |

## Commands

```bash
npm run dev            # builds the data (demo data without TPK_API_BASE), then next dev on :3000
npm run build          # data -> next build (static export to out/) -> fix-export
npm run preview        # serves out/ like Cloudflare Pages on :4173 ("/" -> "/en/", 404 page)
npm run sandbox        # the built site with the real backend, a mailbox and demo accounts on :4180 (see README.md)
npm run typecheck && npm run lint && npm test
npm run test:e2e       # Playwright against a build with demo data and the real backend code on a test server (tests/support)
node scripts/audit-frontend.mjs  # with npm run preview running: Anti-Slop measurable rules over every page (see docs/anti-slop-audit.md)
npm run icons          # after editing src/lib/icons.ts (copies outlines from Phosphor Icons, MIT, into src/components/icon-data.ts)
# owner only (need the owner's Cloudflare / Google logins; see docs/cutover.md):
npm run cloudflare:setup   # D1/R2, schema migrations, Pages bindings and variables by API, .cloudflare.local.json (use -- --dry first)
npm run cron:deploy        # the timers Worker
npm run script:deploy      # the mail relay in Apps Script
```

## Definition of done

1. `npm run typecheck && npm run lint && npm test` pass.
2. `npm run build` passes. It typechecks the tests and builds every page.
3. UI changes look right in **both languages** and **both themes**, on a phone (390 px) and on a desktop.
4. Every new string is in **both** `src/lib/i18n/en.ts` and `id.ts`.
5. If the data contract changed, `src/lib/types.ts`, `worker/src/public.ts` and `src/lib/public-data.ts` agree.
6. A schema change is a new file in `worker/migrations/` with added columns only. List it in `scripts/cloudflare-setup.mjs`. Apply it to the live database before you push the code that uses it.
7. Update the docs when behavior changes. A key decision gets an entry in DECISIONS.md.

## How the owner wants work done

- **Commit locally after each piece of work** (typecheck, lint, unit tests and build are green). **Do not push, run the Playwright suite or touch CI or deploys until the owner says so.** End commit messages with the Co-Authored-By line that the session gives.
- Never force-push. Never rewrite pushed history. Never commit `.env*`, `.cloudflare.local.json`, `.apps-script.local.json`, `src/generated/`, `public/media/` or `out/`.
- Never read or use the stored credentials of the owner (git, clasp and wrangler files), except through the sanctioned scripts. Ask the owner instead.
- Ask the owner about Indonesian wording. The owner is a native speaker. The glossary is the one from v1. The words GM, one-shot and safety tools stay in English.
- The UI rules for real users are mandatory:
  - Body text is 17 px. Nothing is under 14 px.
  - Controls are at least 44 px.
  - Labels sit above fields.
  - Use one accent.
  - Put words next to colors.
  - Focus is visible.
  - Both themes work.
- The look is a minimal tavern (ADR-30, [design.md](design.md)):
  - Warm paper, ink and one oxblood accent.
  - EB Garamond for heads. Plus Jakarta Sans for everything that people read, with facts such as dates and prices.
  - The covers are the only full color.
  - Four tavern touches: an oak strip, a double rule, a nail on each card and the book face.
  - A sixth touch needs a reason that you write in design.md first.

## Hard rules

- **Public data is a fixed list of fields** (`buildPublic` in `worker/src/public.ts`, served as `/api/live` and `/api/public`). Never add an email, an admin note, a status, a phone number or a hidden or held row to it. A phone number leaves the backend only through `POST /api/contact` (rate-limited, one Game Master at a time).
- **Do not trust any text that the site shows.** Render it as text (React escapes it). Never render it as HTML. Use a link only after you check it (`isGoogleMapsUrl`, `cleanDiscord`, `cleanInstagram`, `isPhone`). Check it again at the build and in the browser (`parsePublicData`), whatever the backend promised.
- **Admin power comes only from a valid session whose email is the owner or is on the `admins` table** (`isAdmin`). Nothing that the page sends grants it.
- **One rules module.** The rules that make a game or profile valid live in `src/lib/`. `worker/src/rules.ts` imports them. Change a rule in one place. Never copy a rule.
- **The backend never has a service hard-wired.** `handle()` receives D1, R2, mail, the clock and `fetch` from outside. For this reason the node:test world and the Playwright test server run the real code. Keep it that way.
- **No secret in a log, an error or the repo.** The backend stores only hashes of login links and sessions. The backend checks `Origin` on every write.
- **Apps Script is not Node.** It has no `URL`, no `fetch` and no `import`. Keep Google calls out of the pure helpers (names that end in `_`), so that the tests can load them in a sandbox.
- **Do not write words in JSX.** Use `t("key")`. The lint rule enforces this.
- **Icons are inline Phosphor outlines (MIT).** The notice is in THIRD_PARTY_NOTICES.md. The page needs no credit line. To add an icon, add it in `src/lib/icons.ts`, then run `npm run icons`.
- **A build that cannot get good data must fail.** It must not publish an empty site or a demo site (`scripts/build-data.mjs`).

## Engineering rules (the rule files of the owner, adapted)

- Make the smallest change that works. Match the code around it. Put no TODO or placeholder logic in `src/`, `worker/` or `scripts/`. Comments say why.
- Do not trust external input. Check shape, type and range at the boundary. The checks in the form are a convenience, not a guarantee.
- Use Server Components by default. Use `"use client"` only for interaction (filters, contact buttons, theme and language switches, the account and admin pages). Never lazy-load anything that a first tap depends on.
- Filters and sort live in the URL (`?q=…&where=online`), so that people can share a view.
- Put structured data (JSON-LD) on every public content page (`src/lib/seo.ts`). Put a canonical link and hreflang on each page. Keep the sitemap and robots.
- Performance: The build crops pictures and converts them to WebP. Cards use the small size. The first pictures on a page load eagerly (`priority`). The rest load lazily. Measure before you optimize.
- Security: The Content Security Policy is in `public/_headers`. Review it when you add a script or host. CI runs `npm audit`. Keep secrets out of the repo. Every `NEXT_PUBLIC_*` value is public by design.
- Tests:
  - Write unit tests for pure logic and for the backend through `handle()` (`tests/support/worker-env.ts`: in-memory SQLite, bucket, mailbox and clock). Do not mock the internals of the handler.
  - Write Playwright tests for the player, account and admin journeys against the real backend code.
  - A flaky test is a P1 bug.
  - A bug fix gets a regression test.
- Documentation: README, runbook and curation guides, architecture with Mermaid diagrams, and DECISIONS.md. Add examples (`@example`) to helpers whose use is not obvious.
- Not applicable: Docker and connection pooling.
