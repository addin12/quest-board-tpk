<div align="center">

# ⚔ Quest Board TPK

**Find your table. Message your Game Master.**

Quest Board is a free noticeboard for tabletop RPG games in Jabodetabek and online. The Pandemonium Kollektive (TPK) runs it. It has two languages: English and Bahasa Indonesia.
Game Masters sign in with their email and list their games. Admins review the games on a page of the site. Players message the GM directly on WhatsApp, Discord or Instagram.

[![CI](https://github.com/addin12/quest-board-tpk/actions/workflows/ci.yml/badge.svg)](https://github.com/addin12/quest-board-tpk/actions/workflows/ci.yml)
![Node 22.13+](https://img.shields.io/badge/node-%E2%89%A522.13-3c873a)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![License MIT](https://img.shields.io/badge/license-MIT-blue)

</div>

> This is the community edition. It has **no bookings and no payments.** An account is only a verified email. The email lets a Game Master edit their own
> listings. The earlier version with seat booking is [Quest Board v1](https://github.com/addin12/Quest-Board) (tag `v1.0-booking`).

## How it works

```
GM signs in with an emailed link and fills in a game  →  the game is live at once (scam wording waits for an admin)
        →  players browse, filter and tap “Message on WhatsApp” (the site fetches the number on the tap)
```

- **For players:** Browse and filter the games. The filters are system, genre, online or in person, city, language, level and free. Open a game and tap the WhatsApp button. The chat opens with a message ready to send. Some GMs also share a Discord or an Instagram account.
- **For Game Masters:** Each GM has one profile and as many games as they run. A game is live when the GM saves it. The GM can edit a game, mark it full or remove it. The GM can also remove their own account.
- **For admins:** One page shows what the site holds or what players report. It has a preview of the card and automatic checks for scam wording and for a missing date or number. It has one-click release or hide with reasons, undo, bulk release and keyboard shortcuts. To add an admin, enter one email address.
- **Cost:** Nothing. The site uses the free plans of Cloudflare (Pages, D1, R2, a timer Worker and Turnstile) and GitHub. A small Google Apps Script sends the email from the owner's Gmail.

More: [architecture](docs/architecture.md) · [the backend](docs/backend.md) · [going live](docs/cutover.md) · [runbook](docs/runbook.md) · [for admins](docs/curation.md) · [decisions](DECISIONS.md)

## What it looks like

The screenshots show made-up data from a local build.

| | |
|---|---|
| ![The home page](docs/images/home.png) | ![The games list](docs/images/games.png) |
| ![A game's page, with the way to message the Game Master](docs/images/game-page.png) | ![The admin review screen: a queue, the checks, approve or reject](docs/images/admin-review.png) |

![A game's page on a phone, in Bahasa Indonesia](docs/images/game-page-id-phone.png)

## Quick start (demo data, no accounts needed)

You need **Node.js 22.13 or later**.

```bash
npm install
npm run dev          # http://localhost:3000/en/  (44 demo games, 12 demo GMs: data/sample.json plus data/sample-more.json)
```

```bash
npm run build        # the static site, in out/
npm run preview      # http://localhost:4173, served like Cloudflare Pages
```

### Try the site by hand before it goes live: the sandbox

```bash
npm run sandbox      # builds the site, then http://localhost:4180/__sandbox/
```

The sandbox is the built site with the **real backend**. The backend keeps its data in a SQLite file in `.sandbox/` (git-ignored). Sign-in, profiles, games, pictures and the admin review all work. The data stays between runs.

The sandbox has no connection to the live site. It has no Cloudflare credentials and no mail relay. It does not send a sign-in email. The email appears in the sandbox mailbox (`/__sandbox/mail`) and its link works.

The page `/__sandbox/` has these items:
- One-click sign-in for four demo accounts: a Game Master with games, a new Game Master, a Game Master held for review, and the admin.
- A sign-in for any address.
- A reset button.

To reuse the site already in `out/`, run `npm run sandbox -- --skip-build`.

To let other people try the sandbox, run `npm run sandbox -- --share`. The command opens a temporary public link and prints it. The link uses a free Cloudflare quick tunnel. The tunnel needs `cloudflared` but no account.

Guests have these limits:
- Guests can use the demo accounts and the mailbox.
- The admin sign-in needs a key. The command prints the key only in your terminal.
- Guests cannot reset the data or sign in as any address.

The link stops when you stop the command. The sandbox keeps its own data. It has no connection to the live database, pictures or mail. Run `npm run sandbox:check` to test these limits.

## Commands

| Command | What it does |
|---|---|
| `npm run sandbox` | Runs the local sandbox above: the site with the real backend, a mailbox and demo accounts, at http://localhost:4180/__sandbox/ |
| `npm run dev` | Builds the data, then runs the development server |
| `npm run build` | Runs the data build, then `next build` (static export to `out/`), then `fix-export` |
| `npm run preview` | Serves `out/` like Cloudflare Pages (`/` → `/en/`, a 404 page) |
| `npm run typecheck` · `npm run lint` | TypeScript (it also checks that both languages have every string) · ESLint (it also refuses words typed straight into JSX) |
| `npm test` | Unit tests (`node:test`) for the backend through its HTTP handler on an in-memory SQLite, for the site's logic, and for the mail relay's `Code.gs` in a sandbox |
| `npm run test:e2e` | Builds with demo data and runs the real backend code on a test server, then runs Playwright (Chromium, Firefox, WebKit) |
| `npm run cloudflare:setup` · `npm run cron:deploy` · `npm run script:deploy` | Owner only. They create the Cloudflare resources, deploy the timer Worker and push the mail relay (see [docs/cutover.md](docs/cutover.md)) |
| `npm run icons` | Copies the icons listed in `src/lib/icons.ts` from Phosphor Icons (MIT) into the site |

## Configuration

The build reads all of these variables. If you set none of them, the site builds with demo data.

| Variable | Use |
|---|---|
| `TPK_API_BASE`, `TPK_BUILD_KEY` | The site's own address and the secret build key. The build uses them to get the real data and pictures from the Cloudflare backend (`/api/public`). If both are unset, the build uses demo data. Never use the prefix `NEXT_PUBLIC_` for them. |
| `NEXT_PUBLIC_SITE_URL` | The site's address for the sitemap, canonical links and emails. |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | The public site key of Cloudflare Turnstile (the robot check on the sign-in form). If it is empty, the form has no check. |
| `NEXT_PUBLIC_REPORT_URL` | Optional. The address where players report a listing. |

The backend settings (database, bucket and secrets) are bindings and encrypted variables of the Pages project. They are not files. See [docs/backend.md](docs/backend.md) and [docs/cutover.md](docs/cutover.md).

## Project layout

```
worker/ functions/   the backend (D1, R2) · cron/   the timers Worker · apps-script/   the mail relay · docs/   guides · scripts/   build and tooling
src/app/[lang]/   the pages (en, id) · src/components/   UI, admin/ is the review page · src/lib/   logic and strings
tests/   unit, e2e, and support (an in-memory database and bucket) · data/sample.json   demo data
```

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md) and [CLAUDE.md](CLAUDE.md). To report a security problem, read [SECURITY.md](SECURITY.md).

A change is complete when these conditions are true:
- `npm run typecheck`, `npm run lint`, `npm test` and `npm run build` pass.
- New interface text exists in English and in Indonesian.
- Both themes and a phone width look correct.

---

<sub>Icons: [Phosphor Icons](https://phosphoricons.com) (MIT, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). The illustrations are original and the code draws them. Quest Board TPK is a community project and takes no payments. Players and Game Masters arrange everything between themselves. The code uses the [MIT License](LICENSE).</sub>
