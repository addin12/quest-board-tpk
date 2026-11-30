# Security policy

Volunteers run Quest Board TPK for a community. Support is best effort. We welcome a vulnerability report and we will read it.

## Report a vulnerability

Report it **privately**. On GitHub, open the **Security** tab of the repository and select **Report a vulnerability** (https://github.com/addin12/quest-board-tpk/security/advisories/new).

Do not open a public issue. Do not post the report anywhere else until we fix the problem. Tell us what you found, how to reproduce it, and what it lets someone do. We aim to acknowledge a report within about a week.

**In scope:**

- The website and the admin page.
- The backend in `worker/` and `functions/`.
- The mail relay in `apps-script/`.
- The configuration of these parts. One example is a secret that ends up in a page or in the repository.

**Out of scope:**

- Problems in Google, Cloudflare or GitHub. Report these to them.
- A listing that looks like a scam. Use the *Report this listing* link on the game's page.

## What data this project holds

- **A Game Master's profile.** It has a name, a short bio, a city, an optional photo and a WhatsApp number. It can have an optional Discord and Instagram username. It also has the email address, which is the sign-in. The site never shows the email.
- **A game's details.** These are the description, place, date, price information and an optional cover picture.
- **Where the data lives.** A Cloudflare D1 database and an R2 bucket hold it in the owner's Cloudflare account. The bucket holds pictures and daily backups.

The public site shows only what a Game Master agreed to show with the consent box. There are no player accounts and no payments. The only cookie is the session of the signed-in Game Master.

A Game Master can erase their own account and pictures. The site erases an account that nobody used for 24 months. The site sends a warning email before it does this.

The owner can turn on the visit counter of Cloudflare. The counter counts page views only. It holds no personal data.

## How we protect it

- The site is static files. The only server code is the backend in `worker/`.
- Sign-in uses an emailed one-time link. The link works for 15 minutes and one time. The backend stores only hashes of links and sessions.
- Every write checks the `Origin` of the site.
- Cloudflare Turnstile protects the sign-in request when the owner sets its secret.
- The backend limits the rate of sign-ins, uploads and writes.
- The admin API accepts a signed-in session only when its email is on the Admins list.
- The backend identifies pictures by their bytes. Only approved pictures are public.
- Anyone can read the public data (it has no phone numbers) through the cached `/api/live`. The build reads it with the secret build key.
- The backend gives a phone number to one Game Master at a time, on a tap (`/api/contact`). The backend limits the rate of these requests.
- The site sends a strict Content-Security-Policy and the usual security headers (see `public/_headers`).
- Secrets live only in the encrypted variables of the Pages project and in the secrets of the Workers. They are never in the repository.
- CI audits the dependencies on every push. Dependabot watches them every week.
- [docs/runbook.md](docs/runbook.md) has the procedures for a leaked key, a restore from backup and a listing that must come down.

## Never commit these items

Never commit secrets such as deploy hooks, build keys and tokens. Never commit the data of a real person. We invented the sample data in `data/`.
