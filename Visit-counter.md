# Visit counter

Every Slim Killer website can count its own visits: which pages people open, which
buttons they tap, which forms they send, and where they came from. It needs no cookies,
no consent card and no other company. The numbers stay in the site's own database.

> It is built to need no consent in the markets we sell to. Since 5 February 2026 the
> UK's Data (Use and Access) Act allows statistics like these without consent, as long
> as visitors can say no; South Africa, Australia, New Zealand and the US have no
> cookie-consent rule for first-party counts. France's rules allow it too, with one more
> condition: single events kept for at most 25 months (`VISIT_EVENTS_MONTHS=25`).
> Google Analytics, if a site uses it too, still sits behind the cookie card.

## Switching it on for a site

1. Run `php hammer migrate` and `php hammer web:install` on the host (after updating
   Slim Killer). `web:install` writes `cp/visit.php` into the web root.
2. Set `TIMEZONE` in `.env`, for example `Africa/Johannesburg`, so a day starts at the
   business's midnight.
3. Add the script to every page of the Astro site, before `</body>`:

   ```html
   <script src="/cp/assets/visits.js" defer></script>
   ```

4. Add a "Site statistics" switch to the site's privacy settings. When the visitor
   switches it off, save `{ "choices": { "statistics": false } }` in localStorage
   under `privacy-choices`, and the script stops counting.
5. Say so in the site's privacy policy (see "What to tell visitors" below).

Cron does the rest: `hammer cron:run` runs the `visits` job every hour.

## What it counts

| Event | When | Label |
|---|---|---|
| `page` | A page opens | |
| `tap` | A tap on a WhatsApp, email or phone link | `WhatsApp: ` and the button's words |
| `tap` | A tap on anything marked `data-count="Name"` | `Name` |
| `form` | The page fires a `form-sent` event (the contact form does) | the form's name |
| `missing` | The site's 404 page opens: an address that doesn't exist | where the link was: a page of this site, another site's address, or nothing when typed |

**Pages not found** show broken links and old addresses: after a move from WordPress,
old posts still found by Google or shared on Facebook. Each one is listed with where
its link was, like "/old-prices/ (from /services/)": fix that link, or add the old
address to the site's redirects. Only browsers that run the script are counted, so the
robots trying `/wp-login.php` mostly stay out. `cp/not-found.php` marks the 404 page for
the script, so the 404 page needs the script like every other page.

Each event also records the page's path (never its query), the kind of device (phone,
tablet, computer) and the visit's [[source|Glossary#source]]:

1. Campaign tags in the address (`utm_source`, `utm_medium`, `utm_campaign`).
2. A Google Ads click (`gclid` in the address): `google / cpc`.
3. The website the visitor came from: search engines (`google / search`), social sites
   (`facebook / social`), or any other website (`example.com / referral`).
4. Otherwise `direct`.

A second page, a tap or a form takes the source of the visitor's first event that day.

## What it never counts

- Browsers that send Do Not Track or Global Privacy Control.
- Visitors who switched "Site statistics" off.
- Robots: search engines, link previews, scripts, and anything without a browser
  description.
- Anything sent from another website.
- Browsers signed in to the control panel, and browsers set to "Don't count this
  browser" on the Visits page. See [[Website bar]].

## What it keeps, and for how long

| What | Kept |
|---|---|
| Single events, with a [[visitor code|Glossary#visitor-code]] | For good, or `VISIT_EVENTS_MONTHS` months if the site sets it (25 for France) |
| [[Daily totals|Glossary#daily-totals]], with no visitor codes | For good, always |
| Each day's secret | Until the day ends |
| Internet addresses | Never |

Because the secret is deleted at midnight, a visitor who comes back tomorrow gets a new
code. So "visitors" over a week means visitors added up day by day.

## The visit report

Each person chooses in **Preferences → Emails** when they get the visit report: never,
every day, every week on a day, or every month on a date (or the last day), at an hour
in the site's time zone. Preferences shows when the next one comes.

| Report | Covers | Compared with |
|---|---|---|
| Daily | the day before | the average of the 7 days before |
| Weekly | the 7 days before | the average of the 4 weeks before |
| Monthly | the month up to the day before (sent on the 1st: last month) | the month before that |

Each lists where visitors came from, the pages, the pages not found, the buttons tapped,
the forms sent and the devices.

A **site owner starts with the report weekly, Monday 07:00**; an administrator starts
without it. Each report goes once per period; if the host refuses it, cron tries again on
its next run (every 15 minutes). It is written from the
[[email layout|Glossary#email-layout]], like every email Slim Killer sends.

### The fallback: VISIT_REPORT_TO

While nobody has chosen the report in Preferences, it goes as it always did: yesterday's
numbers, every morning after 06:00, to `VISIT_REPORT_TO`:

```sh
MAIL_FROM="website@example.com"       # a mailbox on the website's own domain
VISIT_REPORT_TO="owner@example.com"
```

Once anyone has chosen it, `VISIT_REPORT_TO` waits.

## Reading the numbers

**In the control panel:** the "Visits" tile on the dashboard opens `/cp/visits`. It
shows the last 7, 30 or 90 days or 12 months, each number next to the same length of
time before it ("+12% on the 30 days before"), visitors day by day, where they came
from, the pages, pages not found, buttons, forms and devices, and today so far. Anyone who can sign in
to the panel can see it, so a site needs a panel user (`hammer user:create`).

**Trying it on a local copy:** `php hammer visits:sample` makes up 400 days of visits to
the pages of the site `CONTENT_DIR` points at (from its last build) (`--fresh` deletes the counter's numbers first). It only runs when `APP_URL` ends in
`.test` or is `localhost`.

**On the server:**

```sh
php hammer visits              # the last 7 days, up to yesterday
php hammer visits --days=30
```

Today is added up after midnight, so the report always ends yesterday.

## What to tell visitors

A line for the privacy policy, to adapt:

> This website counts its own visits: the pages opened, the buttons tapped and the forms
> sent, where the visit came from, and the kind of device. It uses no cookies and keeps
> no internet addresses, and nobody can be recognised from one day to the next. The
> counts stay on this website's own server. To switch it off, open "Privacy settings" at
> the foot of any page. Browsers that ask not to be tracked are never counted.
