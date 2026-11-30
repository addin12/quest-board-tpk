# Design direction

Read this page before you change how the site looks.

- [DECISIONS.md](DECISIONS.md) holds the decisions behind it. ADR-30 is the current direction. ADR-22, 28 and 29 are earlier directions that we dropped.
- [CLAUDE.md](CLAUDE.md) holds the mandatory rules for any screen that real people use.
- The tokens are in `src/app/tokens.css` (light) and `src/app/globals.css` (dark and components).

Design Read: The site is a listing board for tabletop players in Jabodetabek and for the Game Masters who run games for them. It uses a **minimal tavern** language: warm paper, ink, one oxblood accent, four quiet tavern touches and one typeface.

Dial: ENERGY 1 / RHYTHM 2 / MOTION 2. We raised MOTION from 1 on 2026-11-02 (ADR-37).

## Who the site is for

The site is for players who want to find a tabletop game this week, and for the Game Masters who run those games. Most people arrive on a phone, from a WhatsApp link or a search. They read Indonesian or English. They have a few seconds of patience.

The page has one job: *attend*. A person finds a game, reads when and where it runs, and messages the GM. The site takes no bookings and no money. The design must never suggest that it does.

## The idea: a quiet room with a few tavern details

We tried three earlier directions. We dropped them at the request of the owner. They were Halftone (a print poster), a tavern board with oak planks and chains, and a tavern at night. The lesson: when the page looks more like a tavern, it works less well as a place to find a game.

For this reason the page is plain. It has paper, ink, space, rules and the cover art of the listings as the only color. Four touches and one typeface carry the tavern. Each touch has a job. None is decoration.

| Touch | What it is | Why it is there (R-31) |
|---|---|---|
| **Oak strip** (`.oak-strip`) | A band of oak, 6 px high, across the very top and the very foot of every page | It is a beam over the door and a sill under it. It is the one place where the page has a color of its own. It frames the page without a panel. |
| **Double rule** (`.rule-double`, `border-double`) | A thin double line under the masthead, above the footer and above the closing call | An old broadside has a rule under its title in the same way. The rule separates without a heavy bar. It is the only "ornament". |
| **Nail** (`.tack`) | Each game card is a hairline box with a small nail at the top. It looks like a notice on a board. | The product is a board of notices. One dot says this, with no shadow, tilt or texture. |
| **Rank numeral** (`.rank`) | An outlined Garamond numeral in the text zone of each "Browse by system" tile on the home page | The tiles follow the number of games of each system. A number shows this at a glance. The idea comes from "Top today" on style.ai.id. The numeral is faint and decorative, and it never sits over a picture. |
| **Book face** (EB Garamond) | The headings and the wordmark use Garamond, an old-style serif from the 1500s | It has the voice of the menu and broadside of a tavern. This is the one place where type can carry it without a cost to readability. |

## Visual language

- **Palette (R-29).** The two core colors are warm paper and ink. The one accent is oxblood, the red of a wax seal and a painted sign.
  - On paper, the accent is a deep oxblood (contrast 7:1 or better for text and buttons). On the dark stock, it is a lifted brick.
  - Oak appears only in the strip. The nail uses the same color family.
  - Light is the primary stock. Dark is the same room after hours. The preference of the OS decides, unless the person picks a theme (`html[data-theme]`).
- **Type.** EB Garamond (medium) sets the heads and the wordmark. Plus Jakarta Sans sets everything that people read. A designer in Indonesia drew it. It replaced Chivo on 2026-11-02 (ADR-36).
  - Garamond has a small x-height, so the heads are larger. Facts stay in the sans: a date, a price, a seat count or a time (R-06, readability, tabular figures).
  - The owner chose the typeface from seven options: IM Fell English, Alegreya, EB Garamond, Lora, Besley, Almendra and Young Serif. We dropped Fell because it has one thin weight and old-style figures.
  - The smallest text is 14 px. Running text stays near 65 characters wide.
  - **Weights (unslop audit, 2026-11-03):** Use 400 for text and labels. Use 500 for facts, values, links and buttons. Use 600 only for the filled primary button and the "full" tag. Never use 700. The hierarchy comes from size and color.
  - Plus Jakarta Sans loads as a variable font, so 500 and 600 are real weights. Digits are tabular everywhere (`body`).
- **Home hero.** One centered column holds the headline, the intro, the search and the prompt "Do you run games?". The soonest game does not show twice. It is the first card of "Starting soon" below (six cards, soonest first). The list "New to tabletop RPGs?" skips the first row. The search field keeps its label left-aligned above it.
- **Shape.** Photographs and wells are square or nearly square (radii of 2 to 4 px). Tags are small rectangles, not pills (R-11). Ruled lists use a bar of 2 px and hairlines.
- **Nothing is drawn.** The page itself has no planks, chains, frames, shadows, dot screens, icons beside labels, gradients or grain. The brand marks and the genre icons stay.
  - There is one exception (R-01, with its reason). A listing **without a picture** shows its color field with a soft light from the corner and a little grain (`.grain`). A bare card then still reads as a poster and not as an empty box.
- **Masthead links.** No underlines. The current page sits in a tinted rounded rectangle. Any other link gets a neutral one on hover. "List your game" is the one filled accent button. It has the same look as the page buttons.
- **Masthead controls.** A light/dark toggle and the language switch in capitals, EN and ID. The toggle names the mode that it switches to. It shows a moon and "Dark" while the page is light. Under 1024 px it shows only the icon. The footer has no second theme control.
- **Layout.**
  - **Home:** A left-set head and the search. The next six games sit in a grid of cards, three across. The game systems sit in a grid of tiles. A tile shows the book cover of the publisher where we know one. Otherwise it shows the cover of the soonest listing of the system (ADR-34). It also shows the name and the number of games that use the system. A button beside the heading opens the page with all systems. The genres, play styles and mechanics are text cards with the name and the count and no picture (ADR-60). Beginner games sit as rows beside a short text. A closing call sits under a double rule.
  - **Inner pages:** They open straight on their list, listing or form under the masthead.
  - **Game page, from 1024 px:** Two columns. The first column has the cover with the facts list under it (no empty space under the picture). The second column has the title, the Game Master and the contact box (a plain tinted well). Then come the text blocks, stacked with their headings above. The blocks are About this game, Schedule, Content warnings and Safety tools side by side, the tags and the listing date.
  - **Game page on a phone:** One column in this order: cover, title and contact, facts, text.

## The three dials

| Dial | Setting | In practice |
|---|---|---|
| Energy | 1, calm | One accent. One big heading for each screen. No loud color except the covers of the listings. |
| Rhythm | 2, consistent with a few breaks | Sections share one left edge and one rule style. The genre list, the beginner split and the closing call break the pattern in composition. |
| Motion | 2, a few transitions with a reason | Focus and hover states, and the five motions in the next list. Nothing loops. Nothing links to the scroll. Nothing plays on load. `prefers-reduced-motion` turns all of it off (one global rule in `globals.css`). |

The five motions (R-19: each has a purpose for the user, written here):

1. **The filter sheet on a phone slides up** (220 ms). It is a separate layer. The slide shows where it comes from and where it goes.
2. **The header slides away on the way down and comes back on the way up**, on a phone. The page needs the height. The way back is one flick away.
3. **The games list fades in after a change of page** (220 ms, 6 px). The whole list changed under the thumb of the reader.
4. **A folded section opens and closes smoothly** (the GM form, "More about how you run it"). This works where the browser supports `::details-content`.
5. **The cover morphs from a game card to the game page** (React `<ViewTransition>`, named `cover-<slug>`, the default 250 ms of the browser). The reader sees that it is the same game that they tapped. A page change has no other cue in this place.

## Rules that follow from it

1. Use one accent. A second color needs a reason that you write here.
2. The tavern stays at these five touches (the table above). A sixth touch needs a reason that you write here first. Do not add wood textures, parchment filters, torn edges, flourishes, gold, glow or sword icons. Do not add an illustration that is not the own cover of a listing (R-22, R-23).
   - One exception: the d20 outline beside the wordmark "Quest Board" (`src/components/dice-mark.tsx`). We drew it at the explicit request of the owner. It is the only mark of the site.
   - The system tiles carry the book covers of the publishers (ADR-34, `public/images/systems`). The owner asked for this. `docs/art-credits.md` gives the credits. They are the only pictures that are not the own cover of a listing.
   - Genres, play styles and mechanics are text cards with a short description (ADR-60).
3. Use real content, not templates. Do not add three-step explainers, stat tiles or testimonial rows. How it works has its own page.
4. Every control is at least 44 px in both directions. Labels sit above fields. Focus is always visible.
5. Both languages are first class. Write the Indonesian copy. Do not translate word for word. It can run longer. Nothing may be clipped.
6. Use no em dashes in copy or emails.
7. The first screen on a phone shows what the page is for, not a banner.

## Decisions on the record (2026-10-31)

- **The theme follows the device of the visitor by default.** The header toggle then pins light or dark. We do not force dark on everyone. People read the page mostly on phones in daylight, and the light stock is the primary one. The footer has no theme control, because it repeated the header toggle. A pinned choice stays until the browser forgets it.
- **The tavern stays at four touches and a typeface.** The touches are an oak strip, a double rule, a nail on each card and a rank numeral on the system tiles. The typeface is Garamond. It is quiet on purpose. The owner rejected three heavier directions. To turn it up later, add one touch at a time. Give each touch a reason in the table above.
- **Play styles and mechanics are optional and collapsed** in the listing form of the GM. Genres stay open. The lists are long and most GMs skip them.
- **The product is "Quest Board"** everywhere that people read it. This covers the header, the titles, the emails and their signature, the share text and the structured data. No page names the community behind it (The Pandemonium Kollektive, TPK). The copy says "Game Masters" and "the admins".
- **The games list has pages of nine games.** The pager uses numbered rounded rectangles, 48 px high. The accent fills the current page. When there are more than 7 pages, the pager shows the first page, the last page and the neighbors of the current page with "…".
- **The header stays in view** (sticky, paper-colored) on every page. The language, the theme and the way back are always one tap away on long pages. On a phone the header slides away while the reader moves down.
- **Home blocks vary** (R-05). Systems and genres sit in picture grids. Play styles and mechanics sit side by side as two columns of text cards (stacked on a phone).
  - The filter fields are a bottom sheet on a phone and an inline panel from 640 px.
  - The system field in the GM form and the filters for system, genre, play style and mechanic are searchable lists (ARIA combobox, `SearchPicker`). They replace long dropdowns.
  - The empty list offers "Clear filters" in place.
- **On a phone, the home browse blocks are one row that scrolls sideways.** The next tile peeks in and each tile snaps. From 640 px they are grids. "Starting soon" stays a grid, because the owner asked for no scrollbar there.
- **The systems page has a search box** (`?q=`, accents ignored). 143 tiles are too many to scan. Its closing note tells a Game Master to choose "Other" for a missing system. When you set `NEXT_PUBLIC_REPORT_URL`, it also links to a way to tell the admins.
- **Buttons that lead on carry the number**, for example "All 143 game systems". The hero also asks Game Masters in ("Do you run games?" and the list button), as well as players.

## How to change it

Change a token in `tokens.css` (light) or in the dark blocks of `globals.css` before you change a component. Check both stocks and both languages at a width of 400 px. Run `npm run preview` and `node scripts/audit-frontend.mjs` (see [docs/anti-slop-audit.md](docs/anti-slop-audit.md)). They measure again the rules that you can measure.

- **Play styles and mechanics carry a short description.** It has 25 to 35 words, in our own wording, in English and Indonesian. It sits under the name on the browse pages. These cards are wider than the plain count cards elsewhere. Three cards sit across on a desktop. Each card has the name, the description and then a footer under a hairline. The footer has a dot (filled when the system has games), the count and an arrow. The arrow says that the card opens the list.
- **The phone view (2026-11-04).**
  - A game in a long list (the games list, the games of a Game Master) is one row on a phone. The row shows a small cover, the title, the system, the price, and when and where. The full card stays on the home page and from 640 px.
  - The game page opens with a landscape cover that fills the column, then the title. The facts sit two in a row.
  - A bar above the tab bar keeps the price, the day and WhatsApp within reach. It steps aside while the contact panel is on screen (`StickyContact`).
  - On the home page, the hero is shorter and has one sentence on a phone. "Starting soon" is a row that swipes sideways.
  - The filter sheet pairs the short dropdowns and has a Clear button.
  - We measured at 390, 360 and 320 px. There is no sideways scroll, no tap target under 44 px, no text under 14 px and no axe violation. The games list page went from about 9,700 to 3,000 px. The home page went from 10,300 to 5,500 px.
- **We learned from a marketplace app (GameConsign, 2026-11-04), phone only.**
  - The tab bar has an icon over each label. **List your game** is the accent tab. The bar is 74 px high (`--tabbar-h`).
  - The games list has a row of quick-filter chips under the search: Online, In person, One-shot, Campaign, Beginner friendly and Free. One tap sets a chip. A second tap clears it. The sheet keeps the other filters.
  - The browse pages without a search of their own (Game Master, genres, play styles, mechanics) keep one under the masthead.
  - The home page has a **Browse** grid of four large picture tiles (game systems, genres, play styles, mechanics). The first and the last are wide on a phone. It replaces the two text blocks of styles and mechanics.
  - The contact bar of a game page has a **more** button. It shows when the Game Master gave Discord or Instagram. It opens a sheet with every way to reach the Game Master.
  - We did not copy their two-column image grid for lists, because it makes the games list about 7,500 px long. Rows keep it near 3,000 px. We also did not copy their artwork and type.
- **The game form (2026-11-06, ADR-53).** The form has five steps. They sit beside the notice that they make: the own card of the board, nail and all. On a wide screen the card stays next to the form. On a phone it comes at the last step.
  - Answers are radio buttons and tick boxes with their labels. The short ones sit in small hairline rectangles (the chosen one has an ink border and a light tint). The long ones are tick lists in columns.
  - There are no pills and no icons. The accent is only on the main button.
  - The steps are a row of numbered links like the ones in the masthead.
  - The last step groups the answers in four parts with one "Change" for each part, and posts the form.
- **The account page (2026-11-06, ADR-54).** One centered column with the width of the game form.
  - Games are the main column, with **Add a game** at its head. Each game is a row like the index rows of the board: a small cover, the title and "system · when · places". The status is quiet text at the edge of the row. The actions sit underneath.
  - The profile sits beside the games, as the Game Masters list shows it. It shows how players reach the Game Master.
  - A form takes the place of the page while it is open. The profile form has the frame of the game form. It has a header with Cancel and two parts. The area uses radio buttons in columns. Systems use a search plus a tick list. The card sits beside it.
  - Deleting the account is a plain closing section, not a box.
- **Landing pages and the quiz (2026-11-06, ADR-56).** A landing page is the own board under a plain heading. It has a back link, a one-line lead, the count and the cards. One quiet button leads on to the filters. The sibling pages follow as a row of plain links.
  - The quiz uses the answer boxes of the game form (small hairline rectangles) in one column. The matches sit beside them (under them on a phone). There are three rows as on the index and one accent button.
