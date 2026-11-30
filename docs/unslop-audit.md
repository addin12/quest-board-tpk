# Unslop audit (2026-11-03)

The method is the [unslop](https://github.com/heydamir/unslop) skill by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)). Its licence is CC BY 4.0. The method has these steps: find the signs of AI-looking UI, decide how much to change, set a direction and fix in passes. We keep the credit and the link, as the licence asks. This audit complements the Anti-Slop audit of 2026-11-02 ([anti-slop-audit.md](anti-slop-audit.md)).

## Verdict: light slop (polish mode)

We searched the source with grep and measured the rendered pages. The pages were home, games, a game, systems, Game Masters, how it works and list your game. We measured light and dark themes at 1440 px and 390 px.

**We did not find these items:**

- Gradients, gradient text, glows, colored shadows and shadows of any kind.
- Emoji, exclamation marks, hype words and claims without proof.
- Uppercase tracked labels, italics and negative tracking on small text.
- Looping or bouncy motion, `transition-all` and hover-scale.

The template check passes. "Find your table. Message your Game Master." fits no other product. The corners have 3 to 4 px of radius. This is the notice-board look and we keep it on purpose.

## Direction

- **Product:** A free board where players in Jabodetabek find tabletop RPG games and message the Game Master.
- **Character:** Warm, plain-spoken and a little theatrical.
- **World:** A tavern notice board (paper, an oak strip, ink and wax-seal red).
- **Moments:** The cover art on cards and system tiles. The chrome stays quiet.
- **Signature:** The pinned dot on every card. We use it nowhere else.

## What we found and what we did

| Sign | Where | Result |
|---|---|---|
| Weight 700 on 215 text nodes | Card and spec values, prices, buttons, nav and footer headings (`.btn`, `.label`, `.panel dd` and `.bill dd` at 700, `font-bold` in 50 places) | **Fixed.** Text uses 400. Facts and buttons use 500. Only the filled primary button, the "full" tag and the headings of the app screens use 600. Plus Jakarta Sans is now a variable font. Before, the page loaded it in 400 and 700 only, so a 500 rendered as 400. |
| Digits that are not tabular | Prices, dates and counts | **Fixed** with `font-variant-numeric: tabular-nums` on `body`. |
| "11 font sizes" | Seven fluid tokens that grow with the screen. The pairs 20/21 px and 27/31 px have different roles. | **Not a problem.** We merged nothing. |
| "Empty beige slot for a game with no cover" | Screenshot of the demo build | **Our mistake.** The slots were lazy-loaded images. A full-page screenshot did not wait for them. A game with no cover shows a solid ink or oxblood poster with its title. This is a designed state. We added no fallback to publisher art. |
| Home hero with text only and an empty right half | `src/app/[lang]/page.tsx` | **Changed** (the owner chose this). The soonest listing sits beside the headline as a real playbill. The build makes it from live data. The listing leaves the lists "Starting soon" and "New to tabletop RPGs?", so nothing shows twice. With no listing, the hero keeps its full width. |

Borderline item, left alone: the large ghost rank numerals on the system tiles. They carry information. They show the order of popularity.

## Checks

These checks pass: typecheck, lint, 81 unit tests and the full Playwright suite. The Playwright suite has 213 tests on Chromium, Firefox and WebKit. After the last CSS change, we ran the public and accessibility specs again on Chromium.

We measured the computed styles again on the rebuilt pages. Text at weight 700 went from 215 nodes to 0. The other weights are 400 (467 nodes), 500 (414 nodes) and 600 (12 nodes). The only digits without tabular figures are the ghost rank numerals in the headline typeface.
