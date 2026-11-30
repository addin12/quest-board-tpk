# Going live on the Cloudflare backend

We switched on the backend (ADR-25, [backend.md](backend.md)) with these steps on 2026-10-30. [handoff.md](handoff.md) has the log.

The backend needs a D1 database, an R2 bucket, a few secrets and one email relay. All of them belong to the owner's own accounts.

This page is the shortest path. Keep it for a rebuild from nothing or for a new owner. No real data needed an import when the site went live. The old Sheet held 0 games.

## 1. Create everything in Cloudflare (one command, after one login)

```
npx wrangler login                          a Cloudflare page opens: click Allow
npm run cloudflare:setup -- --dry           read what it will do
npm run cloudflare:setup
```

Switch on R2 one time before you start. Open the dashboard, go to Storage & databases, then R2, and select enable. The plan is free. Cloudflare can ask for a payment method. Cloudflare does not allow this step through the API. The script stops with a message if R2 is off.

The script does these tasks:

- It makes the D1 database `quest-board` and the R2 bucket `quest-board-images`.
- It applies the schema to an empty database.
- It makes a deploy hook for the backend.
- It sets the **bindings and variables** of the Pages project through the Pages API.

The repo has no `wrangler.toml` on purpose. A config file there makes the dashboard lock its variables, and the repo is public. The script keeps what it generates in `.cloudflare.local.json` (git-ignored). Run the script again after each change. It reuses what exists.

If a step fails, do the same steps by hand:

1. Create the D1 database and the R2 bucket in the dashboard.
2. Run `worker/migrations/0001_init.sql` in the D1 console.
3. In the Pages project, open Settings, then Bindings. Add D1 `DB` and R2 `IMAGES`.

## 2. Variables and secrets (the script sets these)

| Name | Kind | Value |
|---|---|---|
| `OWNER_EMAIL` | encrypted | The email of the owner. This is the email of the Cloudflare account, or `OWNER_EMAIL=… npm run cloudflare:setup`. This email is always an admin. |
| `SITE_URL` | plain | `https://quest-board-tpk.pages.dev` |
| `BUILD_KEY` | encrypted | The `buildKey` in `.cloudflare.local.json`. |
| `DEPLOY_HOOK` | encrypted | A deploy hook that the script makes (named `backend`). |
| `MAIL_RELAY_URL`, `MAIL_SECRET` | encrypted | The address of the Apps Script web app (already on the project) and the secret from step 3. |
| `MAIL_REPLY_TO` | plain, optional | A mailbox that people read. Replies to sign-in and decision emails go there, not to the sending Gmail (`mailReplyTo` in `.cloudflare.local.json`). |
| `TPK_API_BASE` | plain, used by the build | The address of the site. |
| `TPK_BUILD_KEY` | encrypted, used by the build | The same `buildKey`. |
| `TURNSTILE_SECRET`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | encrypted, plain | Optional. See step 4. |

## 3. Email: sign-in links and decision emails go through your Apps Script

We have no domain of our own to send email from. The backend asks your existing Apps Script to send each message. The script already sends from your Gmail. The limit is 90 emails a day. The relay needs a secret.

```
npm run script:deploy        pushes the relay and makes the mailSecret in .apps-script.local.json
npm run cloudflare:setup     stores that secret as MAIL_SECRET
```

The sending limit of Gmail applies. If the board grows past about 90 sign-ins and decisions a day, switch the mailer to a sending service. The change is in one file: `worker/src/email.ts`.

**Rotate the relay** when its address or secret leaks. We did this one time on 2026-11-03 with no gap in the email service:

1. Push `Code.gs` with a new secret. Create a NEW web-app deployment (`clasp deploy` without `-i`). The old deployment keeps its old secret and keeps working.
2. Put the new `deploymentId` and `mailSecret` in `.apps-script.local.json`. Put the new address in the `mailRelayUrl` override of `.cloudflare.local.json`. The override wins over the deployment id.
3. Run `npm run cloudflare:setup`. Then rebuild through the deploy hook. The Function then reads the new variables.
4. Check the new address without email. Send a request with a bad recipient. The right secret gives the answer `bad_request`. A wrong secret gives the answer `unauthorized`.
5. Only then run `clasp undeploy` for the old deployment id.

## 4. Turnstile (the robot check), optional but recommended

Run `npm run cloudflare:setup -- --turnstile`. The command makes the widget (free) and stores its keys. Rebuild afterwards, because the site key is a build variable.

Without Turnstile the sign-in form still works. Only the limits for each address and each IP apply. Open `/en/account/` in a normal browser. Make sure the button becomes active.

## 5. The timers

Something must call the backend every minute and one time a day.

- The call every minute sends a waiting build.
- The daily call backs up to R2 as JSON and as two CSV files that you can open in a spreadsheet. It also tidies the data and rebuilds, so ended listings leave.

Run `npm run cron:deploy`. The command deploys the Worker in `cron/` with its two cron triggers. It stores the `BUILD_KEY` secret. The plan is free. It needs no GitHub secret. GitHub switches off scheduled workflows after 60 days without repo activity. This rule does not affect the Worker.

## 6. The cutover

1. Redeploy the Pages project (push, or retry the deployment). Then `/api` exists and the build reads from it.
   - On a **fresh project**, the build cannot read an `/api` that does not exist yet. First run `npm run cloudflare:setup -- --backend-only`. The build then uses the empty day-one data. Push. When `/api/health` answers, run the setup again without the flag. Then start a rebuild.
2. Open `/en/account/`. Sign in with the email of the owner. Make sure that you get the email. Open `/en/admin/`.
3. Add the other admins there with their email addresses. Tell the Game Masters to sign in at `/en/list-your-game/`.
4. Nothing reads the Google Forms and the Sheet. Delete them in Google when you want. Keep the Apps Script, because it is the mail relay. Its old triggers delete themselves within one minute of `npm run script:deploy`.

## If something goes wrong

- `GET /api/health` with `Authorization: Bearer <buildKey>` answers counts and tells you if the owner set the deploy hook.
- The `activity` table holds the Activity log. In the D1 console, run `SELECT * FROM activity ORDER BY id DESC LIMIT 50`.
- Backups are in the R2 bucket under `backups/`. To restore, follow the runbook section about a damaged or deleted database (docs/runbook.md). It has the tested path: `npm run restore:sql`, then `wrangler d1 execute --file`.
