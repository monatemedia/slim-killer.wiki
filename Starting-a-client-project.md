# Starting a client project

The order we work in, from the first conversation to a live website the client looks
after. Each step says what to do and how you know it's done. Tick them off in your own
project notes; client names and details never go in this wiki or the repository.

## 1. The client opens a new Gmail account, themselves

Before any work starts, ask the client to open a **new Gmail account for their
business**, on **their own phone or computer**, with **their own phone number** for
recovery. Then they share the sign-in details with you, the way you agreed.

Why the client, and not you:

- **Google limits new accounts per device and per phone number.** It looks at the
  device and number an account was made with. Make accounts for several clients from
  your own phone and Google starts refusing new ones, or asks for phone checks your
  number has used up.
- **The account belongs to the business.** Its recovery phone is theirs, so they never
  lose it if you part ways, and nobody can say you kept their Google account.
- **One account holds everything Google** for the website: Business Profile, Analytics,
  Search Console, the Google Cloud app for backups, and the Google Drive the backups go
  to.

Ask them to leave two-step verification off for now. You'll sign in often while you
set things up, and every code would go to their phone. They switch it on at handover
(step 7).

**Done when:** you can sign in to the new account, and it has the client's phone for
recovery.

## 2. The website, on your own computer

1. Make the site's repository from the Astro starter, in the client's own GitHub
   organization with you as a second owner ([[GitHub for a client site]]), and point your local Slim Killer at
   its content (`CONTENT_DIR`, `SCHEMA_DIR`), with `APP_ENV="local"`: the built site
   at the root of your `.test` address, and email saved to `storage/mail` to look at,
   not sent.
2. Ask about the design brief at the start ([[Not looking AI-made]]). It's on unless you
   opt out.
3. Build the pages, the collections and the contact form ([[Contact form]]).

**Done when:** the site builds with no errors and no warnings, `php hammer site:check
../client-site` (after `npm run build` in its `site/`) shows no FAIL, and every page can
be edited from the local control panel.

## 3. The domain, the host and email

1. Choose the host ([[Choosing a host]]) and run [[hammer doctor]] on it before anything
   else.
2. **Download the domain's DNS zone first** (on Hostinger: Domains, DNS / Nameservers,
   export) and keep it in the project. It shows how email really works before you change
   anything: the MX records name the mail provider (`mx1.hostinger.com` is Hostinger
   Email, `mx1.titan.email` is Titan, Google and Microsoft have their own), the
   `_domainkey` records show who signs with DKIM, and SPF lists who may send. The
   provider decides the website's mail server (`SMTP_HOST`, the contact form's
   `smtpHost`): don't assume it from the web host, as one client on Hostinger had
   Hostinger Email while another had Titan.
3. DNS: point the domain at the host; set SPF and a DMARC record (start with `p=none`,
   with `rua=mailto:` your own address so the reports come to you; for a client's
   domain, also add `clientdomain.com._report._dmarc` with `v=DMARC1` on your own
   domain, or providers won't send another domain's reports to you). Note records that
   look unused for the end of the project, rather than deleting them now.
4. Make the mailbox the website will send from, on the site's own domain, for example
   `website@example.com`, with the mail provider's DNS records (MX, its SPF include and
   DKIM). Save its password in your password manager. Slim Killer doesn't send through
   it yet: that's at go-live (step 6). Always a mailbox for the website, never one of
   the client's own: its password lives in a file on the server, so if that file ever
   leaks, only the website's mailbox is exposed, not the client's inbox.

**Done when:** `hammer doctor` passes on the host, and the domain answers over HTTPS.

## 4. Staging: show the client

1. Install Slim Killer on the host ([[Installing on a new host]]) with
   `APP_ENV="staging"`: search engines are asked not to list a site that isn't
   finished, the panel and the website bar say "Staging", and the doctor warns rather
   than fails.
2. Give the client a control panel account (a welcome link; never type a password for
   them). Show them how to edit a page from their phone.
3. Go through the agreed review rounds. Keep each round's changes in one list.
4. **Email stays off on staging.** Leave `MAIL_FROM`, `VISIT_REPORT_TO`, `ALERTS_TO` and
   the `SMTP_` settings empty, so a test copy never emails the client. Welcome links don't
   need email: `hammer` prints them. To look at the email templates, set the `SMTP_`
   settings and send to yourself only (`VISIT_REPORT_TO` and `ALERTS_TO` your address),
   then `hammer alerts:test`.

**Done when:** the client accepts the site in writing (an email or WhatsApp is enough).

## 5. Google, in the client's account

Signed in as the client's Gmail:

1. **Google Business Profile:** claim or create it, with the same name, address and phone
   as the website.
2. **Google Analytics (GA4)**, if the site uses it: a property, its measurement ID in the
   site, behind the cookie card. Mark the contact form as a key event.
3. **Search Console:** add the domain as a Domain property (a TXT record in its DNS), and
   add yourself as a user ([[Search Console and Bing]]).
4. **Google Cloud, for backups:** the Desktop app and its keys ([[Backups]]).

Then **Bing Webmaster Tools**: sign in with Google, as the client's Gmail (not a new
Microsoft account), and import the site from Search Console in one step.

## 6. Going live (production)

1. Set `APP_ENV="production"`, and run `hammer web:install` again so search engines may
   list the site. From now on the doctor fails on anything a live site needs.
2. Set `TIMEZONE`, so the site's day starts at the business's midnight.
3. **Email** ([[Email]]): `MAIL_FROM` (the mailbox from step 3), and `SMTP_HOST`,
   `SMTP_PORT` and `SMTP_PASSWORD` so it sends through that mailbox. `VISIT_REPORT_TO` is
   the client; `ALERTS_TO` is you, so you hear when something stops working
   ([[Alerts]]). Run `hammer alerts:test`, and in the email's details check for
   `dkim=pass` and `dmarc=pass`.
4. Backups: `hammer backup:connect`, then `hammer backup:key`. **Save the key in your
   password manager** under the client's website. Then `hammer backup` and
   `hammer backup:check`.
5. Redirect the old website's addresses to the new pages, if there was one. List every
   address it had (its sitemap, Search Console's Pages report, and the visit history if
   it had one), and add each old one to `redirects` in the site's `slim-killer.json`,
   pointing at the page that replaces it. Each becomes a single 301. In the first weeks,
   Visits lists **Pages not found** with where each link was: add a redirect for any old
   address that still turns up.
6. Flush the host's CDN.

Then check, in this order:

- [ ] `hammer doctor`: everything passes, backups and email included ("Email goes through
      …").
- [ ] The website opens on one address only (`www` moves to the bare domain, or the
      other way round).
- [ ] Send the contact form once: it arrives, and not in spam.
- [ ] Edit a page from a phone, and see it live within a few minutes.
- [ ] The next morning: the visit report arrives, and cron's backup is on Google Drive.
- [ ] Search Console: `sitemap-index.xml` submitted and read ("Success"), and indexing
      requested for the home page and the main pages. Bing has the sitemap too
      ([[Search Console and Bing]]).

## 7. Handing over

1. The client turns on **two-step verification on their Gmail account**, now that the
   setup is done. Sign in once more with them afterwards, so you know how you'll get a
   code from them when you need one (WhatsApp is usually quickest).
2. The client signs in to the control panel with their own account, sets up two-factor
   and **keeps their recovery codes** somewhere safe.
3. Give them one page in their own words: how to edit, who to call, what the morning
   email means ([[Writing for clients]]).
4. Note in your project notes where everything is: the host, the repository, the Gmail
   account, and which password manager entry holds the backup key.

## 8. After launch

- After a week: a short report to the client (visits, enquiries, anything fixed).
- After a week of DMARC reports in which everything from the domain passes (the
  website's emails, the contact form, the client's own mailbox), move DMARC from
  `p=none` to `p=quarantine` ([[Email]]).
- When the dashboard or the doctor says a new Slim Killer is out: update ([[Installing on a new host]], "Updating Slim Killer"),
  and flush the CDN.
