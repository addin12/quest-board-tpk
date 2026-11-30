# Anti-Slop audit (2026-10-30)

This audit checks the repo against two rule sets:

- **Anti-Slop** (`miqdadbadjuber/Anti-Slop`). It has 40 rules, R-01 to R-40, in three tiers. It also has a Delivery Gate.
- **The anti-slop code skill of b4r7x** (`b4r7x/agent-skills`). It lists seven categories of AI-shaped code.

The agent read both from their public files on 2026-10-30. The agent had only summaries of the rule text. A rule can have more detail than this audit applies.

The audit ran in "After" mode: findings first, then fixes.

Tools:

- `scripts/audit-frontend.mjs` checks the rendered pages. It covers both languages, both color schemes, 390 px and 1280 px, and axe.
- A scan across files looks for unused exports, helpers with one caller, redundant `else`, dividers, comments that restate the code and hedging words.

## Result in one line

The code and the copy were already close to clean. The real findings were few:

- Dead code.
- Em dashes in emails.
- Tap targets under 44 px.
- Images that load lazily above the fold.
- A second timer that we left behind.

We fixed all of them. We left two design decisions to the owner. We did the large cleanup and the three smaller system points afterwards (see the end).

## Fixed

| Rule | Finding | Fix |
|---|---|---|
| R-02 (Hard) | Em dashes in the sign-in and decision emails (the sign-off and the language separator) and in the reason text of the admin | A plain sign-off, the separator `* * *`, and `. ` between the reason and the note |
| R-03 / R-26 (Hard) | The brand link was 35 to 40 px tall. Admin buttons and inputs were 40 px. | `min-h-11` on the brand link. Admin controls use 2.75 rem. The rule in `CLAUDE.md` was already 44 px. |
| R-40 (Hard) | GM photos and the first game cards on `/gms` and on a GM page loaded lazily while they were visible at first paint. | `priority` on the first four GM cards, the profile photo and the first three cards |
| Code 5a/5d | Dead exports: `WhenLine`, `gamesOf`, `COMMUNITY_NAME`, `AdminRecord`, `isScamSignal` | Deleted |
| Code 1e/4d | The header of `scam-signals.ts` described a `lib/moderation.ts` that does not exist (a leftover of Quest Board v1) | We rewrote it. It now says what `checks.ts` does with the file. |
| Code 6a | Two casts `window as unknown as { turnstile }` | One `declare global` for `Window.turnstile` |
| System | `.github/workflows/cron.yml` was a second timer next to the Worker. GitHub also pauses scheduled workflows after 60 idle days. | We deleted it. One timer remains. |

## Measured clean (no finding)

- **Rendered text and layout:** R-02 in rendered text, R-03 horizontal overflow, R-15 generic CTAs and R-16 buzzwords.
- **Links, contrast and controls:** R-24 dead links, R-25 contrast (axe, WCAG 2.2 AA) and R-26 controls without names or labels.
- **Structure:** R-39 landmarks, `lang`, `title`, one `h1`, `alt` on images and pointer cursors.
- **Claims:** R-17, R-18 and R-28 (no invented statistics, testimonials or FAQ). R-36 (no security or performance claims without proof). The statement "your email is never shown" is true by construction, because the public data has no email field.
- **Themes:** R-34 (both themes pass axe).
- **Code:** No `as any`, no `@ts-ignore`, no TODO comments, no hedging comments, no decorative dividers, no `else` after `return` and no filler words in comments.

We accept one exception: the skip link. It is 1 px wide until it gets focus. This is the standard pattern.

## The tavern look (ADR-28, same day)

We checked the look against the rules while we built it. [design.md](../design.md) gives the reasons for each part.

We measured these items:

- R-03: no overflow at 390 px after we made the sign smaller on phones.
- R-25 contrast: axe found none, with both stocks and both languages.
- R-26 targets: only the skip link.
- R-40: the covers of the rail loaded lazily above the fold. They now load eagerly.

We allow R-07 (texture) and R-22 (illustration) with a written purpose. The planks are the board that holds the notices. We drew nothing beyond one chain link.

R-29: two core colors plus one accent. R-23: we made no logo, mascot or avatar.

We did not run the Playwright suite or the Hallmark linter. The owner did not review the look in a real browser.

## The minimal-tavern direction (ADR-30, same day)

The owner tried three directions in one day and asked for a minimal one. [design.md](../design.md) gives the reasons for each part.

We measured again with the audit script (both languages, both stocks, 390 and 1280 px, axe). We found no overflow and no contrast failure. Only the skip link is under 44 px.

- R-05 and R-14: each section has one break in rhythm, not a repeated template. Cards are listings, so an identical structure is by design.
- R-06: the owner chose EB Garamond for heads from seven faces. Facts and running text use Chivo.
- R-07 and R-22: nothing has a texture and we drew nothing. The nail is one CSS dot.
- R-11: tags are rectangles, not pills.
- R-29: paper and ink with one accent.

We did not run the Playwright suite or the Hallmark linter. We did not review the look in a real browser.

## Left for the owner (design judgment, not rule violations)

1. **Home "How it works" block (R-05).** The home page repeated the numbered steps that have their own page. This is the "three-step how it works" template that the rule names. We deleted it from the home page on 2026-10-30. The page `/how-it-works/` stays and is in the nav.
2. **No direction file (R-37).** The direction lives in the stamp at the top of `src/app/globals.css`. [`design.md`](../design.md) now holds the audience, the visual language, the three dials (energy, rhythm, motion) and the reasons for the four waivers. The CSS still holds the stamps of the waivers.
3. **Not reviewed by eye:** R-14 identical cards (they are listings, so an identical structure is by design), R-19 motion, R-20 identity and R-29 palette. The audit saw the Halftone theme. We dropped it later (ADR-29). [design.md](../design.md) describes the tavern-at-night direction.
4. **Not run:** the Playwright suite after these edits. The rule of the owner is not to run it unasked. CI runs it on a push. The unit tests, the typecheck, the lint and the build pass.

## System design: a second look

What holds up:

- One rules module serves the site and the backend. `worker/src/rules.ts` imports from `src/lib`. The form and the server cannot drift apart.
- `handle()` receives everything external from outside. The real code runs in unit tests and browser tests.
- One timer and one mail path.
- The backend stores tokens only as hashes.
- Free tier throughout.

What we recommended, and what happened (same day, after the owner asked for it):

1. **Retire the Google stack code: done** (ADR-27). About 2,200 of 6,600 source lines went away.
   - `Code.gs` is now a mail relay of about 100 lines.
   - We deleted the Forms builder, the generator, the fake Sheet, their tests and two guides.
   - The `TPK_API_URL` and Drive-picture paths are gone from the build.
   - The tag `legacy-google-sheet` marks the last commit with the Sheet stack.
2. **Mail is the weakest link: we made it visible and did not fix it.** Each send now records its last success and its last error. `/api/health` shows them. Mail still uses one Gmail account with a cap of 90 a day and no retry. A retry could send a decision twice. The real fix is a sending service on a domain of the community's own. This domain does not exist yet. `worker/src/email.ts` is one file.
3. **Alerts: done.** A failed daily backup emails the owner and fails the timer. The 10-minute tick emails the owner, at most one time a day, when no backup succeeded in 36 hours. If the mail relay is the part that broke, the email cannot go out. Then `/api/health` is the only place that shows the problem.
4. **Retention: done.** The site warns an account with no sign-in for 24 months. The site deletes the account 30 days later. Admins and the owner never expire. Two constants in `worker/src/retention.ts` hold the numbers.

You can recover from the loss of `.cloudflare.local.json`. The setup makes a new build key and sets it on the project. `npm run cron:deploy` sets it on the Worker.

## Audit of 2026-11-02 (against five reference sites, ADR-37)

We read the rules again from `antislop.md` (R-01 to R-40, Delivery Gate, dials). These are the findings and our actions:

| Rule | Finding | Done |
|---|---|---|
| R-39 | Reduced motion covered only the button press. | One global `prefers-reduced-motion` rule (animations, transitions, scroll behavior, view transitions). A Playwright test checks it. |
| R-05 | The home page repeated one block (title, button, grid) four times. | Play styles and mechanics now sit side by side. |
| R-40 | System tiles loaded pictures of 480 x 600 for tiles of 200 px (about 6 MB over the page). | We made `-sm` copies of 360 x 450. They save 41% of the bytes (`npm run tiles`). |
| R-19 | Motion needs a written purpose and must match the dial. | The owner raised MOTION to 2. design.md lists five motions, each with its purpose. None loops or plays on load. |
| R-27 | An empty list had its way out beside it, not in it. | "Clear filters" is now inside the empty state. |
| R-32 | The new phone sheet and the system picker are keyboard widgets. | A native modal `<dialog>` (focus stays inside, Escape closes) and a standard ARIA combobox (arrows, Enter, Escape). We tested both. |
| R-01 | A grain and light on the card with no picture is a gradient. | Allowed with a written reason (design.md). It appears only where there is no picture. |
| R-33 | My earlier edits used string-replacement scripts. | This batch used the edit tool. The repo has nothing of that kind. |
| R-35 | The latest 14 commits had no full cross-browser run. | We ran it before the push (see the handoff). |

We did not adopt these items, on purpose:

- An animation library (Motion).
- Uiverse components (glow and neon, R-12 and R-13).
- Gradient backdrops (R-01 and R-07).
- Anything that we copy from 21st.dev. The licence of each component is unclear.

Later on the same day:

- We tightened the Game Master page like the game page. The photo is smaller. The games fill a 3 x 2 grid instead of 4 + 2. The "Open games" heading is smaller. The blocks have less space between them.
- The D&D 3e and 3.5e tiles got their own Player's Handbook covers. Before, they shared one picture.

## Live site check, 2026-11-03

We ran the audit script against the live site (`AUDIT_BASE=https://quest-board-tpk.pages.dev`, both languages, both themes, 390 and 1280 px, axe). We also loaded the live pages at phone size.

Findings:

- The Turnstile container on the account page had `aria-label` on a `div` with no role (axe `aria-prohibited-attr`). It now has `role="group"`.
- The empty games list offered no next step. It now has a "List your game" button, like the empty state of the home page.

The rest was clean:

- No overflow and no HTTP errors.
- The skip link is the known 1 px exception.
- The "no landmarks" lines come from the audit script. The script asks for a demo game page that the live site does not have, so it gets the 404 page.
- `net::ERR_ABORTED` on link prefetches is the browser that cancels duplicates. It is not an error.

The sitemap lists 18 addresses. They are both languages of the home, games, systems, genres, styles, mechanics, Game Masters, How it works and List your game pages. The sitemap leaves out the account and admin pages on purpose.
