# Contributing

Thank you for your help. This is a small community project. Small changes with tests are the easiest to review.

## Run the project

You need Node 22.13 or newer.

```bash
npm ci
npm run dev        # http://localhost:3000, with demo data: no accounts needed
```

| Command | What it does |
|---|---|
| `npm run typecheck` | TypeScript, with no emit |
| `npm run lint` | ESLint |
| `npm test` | The unit tests. The real backend runs through its HTTP handler on an in-memory SQLite database and bucket. `Code.gs` runs in a sandbox. |
| `npm run test:e2e` | The browser tests in Chromium, Firefox and WebKit. They build the site first. |
| `npm run build` | The production build. Add `TPK_DATA_FILE=data/empty.json` to build the empty day-one state. |

## Before you open a pull request

1. Make sure `typecheck`, `lint` and `test` pass. If you change a page, make sure `test:e2e` passes. CI runs all of them.
2. Add a test for each behavior that matters. A bug fix gets a regression test. New logic gets a unit test.
3. Keep the change small and in the style of the code around it. [CLAUDE.md](CLAUDE.md) lists the project conventions. [DECISIONS.md](DECISIONS.md) gives the reasons for big choices.
4. Put every string in `src/lib/i18n/en.ts` **and** in `id.ts` under the same key. A test checks this. Keep the pages easy to read for real people. Put labels above fields. Use large tap targets. Use one accent color.
5. Do not put secrets or the data of a real person in the repository, the tests or the screenshots.

## Change the backend

The backend is in `worker/`. It has one handler, `handle()`. The handler receives the database, bucket, mailer, clock and `fetch` from outside. One Pages Function in `functions/` runs the handler.

A push to `main` deploys the backend with the site. The database and the bucket are bindings of the Pages project (see [docs/backend.md](docs/backend.md)).

- A schema change is a new file in `worker/migrations/`. The owner applies it (see [docs/cutover.md](docs/cutover.md)). Say this in the pull request.
- The form and the server need some rules: areas, genres, and phone and link checks. These rules live in `src/lib/`. `worker/src/rules.ts` imports them. Change each rule in one place only.
- Test through `handle()`. `tests/support/worker-env.ts` gives a world with a database, bucket, mailbox and clock. Do not mock the internals of the handler.
- `apps-script/Code.gs` is only the mail relay. The owner runs `npm run script:deploy` to push it. Do not call Google in the helpers whose names end in `_`. A sandbox without Google runs the unit tests of those helpers.

## Report a problem

To report a bug or an idea, open an issue. To report a security problem, read [SECURITY.md](SECURITY.md) and report it privately.
