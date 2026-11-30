# Looking after the board (for admins)

Game Masters publish their own profile and games. **Nothing waits for you.** Your job is to look at what is *held* and what is *reported*. You take down what must not be there.

Open **`/en/admin/`** (or `/id/admin/`) and sign in with your email. The site sends you a link that works one time. If the page says that your account is not an admin, ask the owner to add your email under **Admins**.

## What the site holds and what players report

- **Held** (the *Held* tab, earlier named *Waiting*): A profile or game with wording that looks like a scam. Examples are an OTP, a PIN, "pay to my new account", admin fees, gambling spam and shortened links. A game or profile also goes here when three different visitors report it. It is off the site until you decide. A weekly email tells you how many items the site holds. There is no email for each item.
- **Live** (the *Live* tab): All other listings, newest first. Skim this list now and then. This is the complete moderation of clean listings.
- **Hidden** (the *Hidden* tab): What an admin took down. It shows the reason that the site sent to the Game Master.

## The loop

1. Open the **Held** list and pick one item. The page shows these things:
   - **Checks.** A *Problem* keeps **Release** off until the Game Master fixes it. You judge a *Look closer* item yourself.
   - The number of visitors who **reported** the item.
   - A preview of the item.
   - The contact test button and a private note.
2. **Release** (earlier named *Approve*) puts the item on the site again. The site can email the Game Master. Your decision clears the report count.
3. **Hide…** takes the item down. Tick the reasons and add a few words. The Game Master gets the reasons by email with the link to sign in and fix the item. When the Game Master saves a change, the listing comes back to *Held*. It never goes live by itself again, so you see it.
4. To take a **live** listing down, open it under *Live* and press **Hide…**. When you hide a profile, all games of that Game Master leave the site.

## Quicker ways to work

- **Keyboard:** `J` and `K` select the next and the previous item. `A` releases. `R` hides. `Esc` closes the form.
- **Several items at once:** In the Held list, tick the items that have no problems. Press *Release … selected*.
- **Search:** It finds a title, the name of a GM or the email of a GM.

## What Game Masters do themselves

A Game Master signs in at `/en/account/` with an emailed link. One email is one account. All actions below are live at once.

- Add and change the profile and games. A profile can add 10 games a day and can have 30 open games.
- **Mark a game full.**
- List a game **on request**. The game has no fixed date. Players see "On request" and message the GM. The game stays listed for 90 days. The GM **extends** it with one press. The site sends one email three days before the listing runs out.
- List an in-person game in **several places**.
- **Erase** a game.
- **Erase their account** with all their data and pictures.

Every page that lists games reads the live data every minute. These pages are the home page, the games list, the systems, genres, styles and mechanics pages, and the Game Master pages and list. A change shows within about a minute. The site rebuilds the static copy for search engines later. This takes up to 2 hours, or 10 minutes after a new listing.

## Phone numbers

A visitor sees the WhatsApp number of a Game Master only after a tap on the button. The site asks the backend for that one number. An address can ask for 30 numbers an hour. The number is not in the page. Nobody can copy it from the source or from search results. The site shows the Discord and Instagram names.

## Two profiles, one person

If two profiles share a WhatsApp number, the site flags each profile as *Look closer* with the name of the other profile.

Perhaps the same person has two email addresses. Then open the profile that must go and use **Ask to merge into…**. Nothing moves yet. The person who owns the profile that you keep gets an email. That person sees the other address on their account page and must **Accept** while signed in. Only then do the games move. After that, both emails sign in to one account.

A request that nobody answers lapses after 7 days. You can ask again, at most twice a day.

If you doubt that it is the same person, contact the person yourself first. A copied WhatsApp number proves nothing. You cannot merge owner accounts and admin accounts.

## Other facts

- A game with a date more than one day in the past leaves the site on its own. A campaign stays until its *Keep this listing until* date.
- The cover of a hidden or held game is private. It is public only while the game is live.
- Three strangers can hold a listing when they report it. If this happens to a good listing, **Release** it. The release clears the reports. Three new reports hold it again. The activity log says "held for a look after 3 reports".
- The activity log in the database records each decision and the person who made it. The owner can read it ([runbook](runbook.md)). Decide on the admin page, so that the Game Master gets an email.
- An account that nobody signed in to for two years gets a warning email. The site erases the account 30 days later if nobody uses it. Admins never expire.

## Spot a scam

Players pay GMs directly. The risk is a listing that exists to collect money. Hide the listing when one of these conditions is true. Consider telling the other admins.

- The GM asks for money *before* anything else, and from an account that differs from the profile.
- The GM asks for an OTP, a PIN or a password.
- The GM promises returns.
- The GM uses a shortened link.
- The WhatsApp number and the sign-in email clearly belong to different people.
