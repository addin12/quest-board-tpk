# Architecture

Quest Board TPK is a **static website** with a small **Cloudflare backend** (D1 database, R2 bucket) behind one `/api`.

A Game Master signs in with an emailed link and lists games. A game is live at once. The pages read the live data from the backend between builds. A build only refreshes the static copy.

[DECISIONS.md](../DECISIONS.md) gives the reasons for the choices (ADR-25 to ADR-27 and ADR-48). [backend.md](backend.md) describes the API and the data.

## The parts

```mermaid
flowchart TB
  subgraph CF["Cloudflare (free plan)"]
    PAGES["Pages: static site<br/>/en/… /id/… /en/account/ /en/admin/"]
    FN["Pages Function /api<br/>worker/src/handler.ts"]
    D1[(D1: accounts, profiles,<br/>games, admins, activity)]
    R2[(R2: pictures,<br/>daily backups)]
    CRON["Worker quest-board-cron<br/>every minute + daily"]
    TS[Turnstile]
  end
  GAS["Apps Script mail relay<br/>(the owner's Gmail)"]
  GM[Game Master] -- "emailed one-time link" --> PAGES
  PAGES -- "fetch /api (same origin)" --> FN
  FN --- D1
  FN --- R2
  FN -- "robot check" --> TS
  FN -- "POST mail" --> GAS
  FN -- "deploy hook: 2 h gap, 10 min after a new listing" --> BUILD
  CRON -- "POST /api/cron" --> FN
  BUILD["npm run build<br/>build-data.mjs → next build"] -- "GET /api/public, /api/img (build key)" --> FN
  BUILD --> PAGES
  P[Player] --> PAGES
  P -- "WhatsApp / Discord / Instagram" --> GM
```

| Part | Where | Job |
|---|---|---|
| Site | `src/` (Next.js static export) | The public pages in English and Indonesian, the sign-in and account pages, and the admin page. |
| Backend | `worker/`, `functions/api/[[path]].ts` | Accounts, profiles, games, review, pictures, builds and backups. It has one handler that receives everything from outside. |
| Build | `scripts/build-data.mjs`, `fix-export.mjs` | Gets the public JSON and **checks it again**. Downloads and crops the pictures. Writes `src/generated/data.json`. |
| Timers | `cron/worker.ts` | A tick every minute sends a waiting build. A daily job makes a backup, tidies the data and rebuilds, so ended listings leave. |
| Mail relay | `apps-script/Code.gs` | Sends the emails of the backend from the owner's Gmail. We have no domain of our own. The limit is 90 emails a day. |

## The life of a listing

```mermaid
stateDiagram-v2
  [*] --> approved: GM saves a game (clean wording)
  [*] --> pending: GM saves a game (scam wording)
  pending --> approved: GM fixes the wording, or an admin releases it
  approved --> pending: GM adds scam wording, or 3 visitors report it
  approved --> rejected: admin hides it (with a reason)
  rejected --> pending: GM edits it
  pending --> rejected: admin hides it
  rejected --> approved: admin releases it
  approved --> approved: GM edits it or marks it full
  approved --> [*]: the date passes, or the GM removes it
```

A game is public only when it meets all of these conditions:

- The game has the status `approved`.
- The GM has the status `approved`.
- The game has not expired.

`/api/live` and `/api/public` (for the build) give only these games.

Each page that lists games starts from the data of the build. Then it follows `/api/live` (ADR-50). These pages are the home page, the games page, the four all-of-them pages, and the Game Master pages and list.

The site keeps the words from before the publish-first change (ADR-48). It shows `approved` as **Live**, `pending` as **Held** and `rejected` as **Hidden**.

## How a listing goes live, step by step

```mermaid
sequenceDiagram
  participant G as Game Master
  participant F as /api (Pages Function)
  participant D as D1
  participant V as Visitor's browser
  participant C as Cloudflare Pages
  G->>F: PUT /api/profile or POST /api/games (session cookie)
  F->>D: scam wording? no: status approved, was_live; yes: pending
  F-->>G: {status}
  F->>F: mark "something public changed" (urgent if it just went live)
  V->>F: GET /api/live (cached about 20 seconds at the edge)
  F-->>V: public data, no phone numbers
  Note over V: the list and the pages show it within a minute
  V->>F: POST /api/contact {gm} on a tap on WhatsApp
  F-->>V: that one number (rate-limited); the chat opens
  F->>C: deploy hook, within 10 minutes if urgent, else within 2 hours
  C->>F: GET /api/public and /api/img/… (Authorization: Bearer key)
  C->>C: build the static copy: pages, sitemap, previews
```

## Security in short

- **The public JSON never contains** emails, notes, phone numbers, hidden rows or held rows. It copies a fixed list of fields. A test checks this. The build and the browser check the data again (`src/lib/public-data.ts`) and drop each wrong item.
- **Sign-in** uses a one-time emailed link that works for 15 minutes. The backend stores only hashes of links and sessions. The session cookie is `HttpOnly` and `SameSite=Lax`. Every write checks the `Origin` of the site. Turnstile protects sign-in and uploads. The backend limits their rate.
- **Admin power** comes only from the email of the session. The email must be the owner or be on the `admins` table. Nothing that the page sends can give this power.
- **One rules module** checks a game for the form and for the server. `src/lib/` holds it and `worker/src/rules.ts` imports it. The form and the server cannot drift apart.
- **Pictures:** The backend identifies a picture by its bytes (WebP, JPEG, PNG). The backend limits the size. The site serves publicly only the pictures of live listings. The cache keeps them without an end date. A new picture has a new key.
- **WhatsApp numbers** are not in the public data, the HTML or the build. A tap asks `POST /api/contact` for the number of one Game Master. The backend limits the rate per address and in total. A scraper must tap and can get only a few numbers at a time. The GM agrees to this when the GM saves the profile.
- **Content** is plain text. React escapes it. A GM cannot add HTML or link markup. A map link must be a Google Maps link. A Discord link must be a Discord link. An Instagram entry must be a username or an instagram.com profile link. The site stores it as the plain username. The site drops all other entries.
- **Headers** (`public/_headers`) set a Content Security Policy. The policy allows scripts only from the site and from Turnstile.

## Where things are

```
worker/             the backend: handler, rules, store, auth, images, backup, email; migrations/ is the schema
functions/          the one Pages Function that wires D1 and R2 to the handler
cron/               the timers Worker
apps-script/        the mail relay (Code.gs) and its manifest
docs/               this file, backend, cutover, runbook, curation guide, handoff, the audit
scripts/            build-data, fix-export, preview, icons, e2e-build, cloudflare-setup, cron-deploy, push-apps-script, audit-frontend
src/app/[lang]/     the pages: home, games, games/[slug], gms, gm/[slug], how-it-works, list-your-game, account, admin
src/components/     UI pieces; account/ is the GM's pages, admin/ is the curation page
src/lib/            pure logic (types, data check, rules, filters, contact, checks, admin view), i18n/
tests/unit/         node:test: the backend through handle() on in-memory SQLite, site logic, the mail relay
tests/e2e/          Playwright against the real backend code on a test server (tests/support/)
data/sample.json    demo data, used when TPK_API_BASE is not set
```
