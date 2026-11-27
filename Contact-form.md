# Contact form

How a Slim Killer website takes enquiries without a phone call: a form that emails the
business, built so it never floods the host with email and never loses a message.

The code is the **contact form helper**, one PHP file in the private repository
`monatemedia/slim-killer-forms` (`src/contact.php`), with its own tests. Words used here
are in the [[Glossary]], under Forms.

## On a website

1. **The file.** Copy `src/contact.php` into the site's `site/public/` as `contact.php`.
   It is a copy: change it in `slim-killer-forms`, with tests, then copy it again.
2. **Its settings.** The site's build writes `contact-config.php` from
   `content/settings/index.md`: who receives the messages (the site's email), the
   address they come from (`contactForm.from`), the business name and the site's own
   addresses. On monatemedia.com that is `site/src/pages/contact-config.php.ts`.
3. **The form.** The `ContactForm` component posts to `/contact.php` with the fields
   `name`, `contact` (WhatsApp number or email), `website` (optional) and `message`,
   plus the hidden field `company_fax` and `started` (set by the page's script).
   **For visitors from abroad**, set `'fields' => 'phoneAndEmail'`: the form then has
   `phone` (international form, `type="tel"` so phones show the number pad, starting
   with `+`, the page's script grouping the digits as they're typed) and `email`, both
   needed, and no `contact` or `website`. The server checks both itself; the script only
   helps people type. First built for a tour operator whose visitors are mostly from
   Germany, Austria and Switzerland.
4. **Two small pages** for visitors without JavaScript: `/contact/thanks/` and
   `/contact/problem/`, kept out of search results.

`npm run dev` doesn't run PHP, so the form only sends on the host. To try it on your
computer: `npm run build`, then `php -S localhost:8000` in `site/dist`.

## What it does with a message

| Situation | What happens |
|---|---|
| A normal day | Emailed to the business at once. Replying answers the visitor: Reply-To for an email address, a `wa.me` link for a WhatsApp number. |
| Busy: 10 emails already this hour | The **circuit breaker** turns on. The business gets one email: "Your contact form is busy". New messages are **held** and sent together every 15 minutes. After a quiet spell it turns off. |
| The host can't send | The message is held and tried again by the next **send what is due**. The visitor is thanked: their message is safe. |
| 200 already held | The visitor is asked to WhatsApp instead. |
| A bot (hidden field, or sent in under 3 seconds) | Thanked, nothing sent. |
| One visitor, more than 5 an hour | Asked to WhatsApp instead. |
| Posted from another website | Refused. |

However busy the day, the form sends at most 15 emails in the hour the circuit breaker
turns on (10 one by one, the busy notice, and up to 4 batches), and 4 an hour after that
while it stays busy: one batch every 15 minutes, however many messages are in it. That is
why the host never blocks the account.

## What it keeps

Only what it must, in the data folder (`dataDir`), outside the website, readable by the
account only:

- a **held message** (what the visitor typed, and when), deleted the moment it is sent;
- the times emails went out in the last hour;
- per visitor, the times of their messages, in a file named by a hash: no address.

Nothing else: no database, no copy of sent messages, no log. The privacy policy says so.

## Cron: one line

Something must send a batch when it is due, even if nobody writes in. On a host with
Slim Killer, the one cron line (`hammer cron:run`, every minute) does it: it loads the
live release's `contact.php` and sends what is due, so the website needs no cron line of
its own. On a website without Slim Killer, add `php contact.php send-due` as a cron job
every minute, with the website's PHP (on Hostinger `/opt/alt/php84/usr/bin/php`).

Without `dataDir`, held messages are kept in a folder named after the website's first
address. On Slim Killer each publish puts the website in a new folder, so a folder named
after where `contact.php` sits would leave held messages behind.

## Before a site goes live

- [ ] `contactForm.from` is a mailbox of the website's own, such as
      `website@example.com`, never one of the client's own mailboxes. Its password sits in
      Slim Killer's `.env` on the server; if the server is ever broken into, a website
      mailbox is all that's exposed, not the client's inbox and everything in it, and
      its password can be changed without disturbing anyone's email.
- [ ] While testing, messages go to you (the site's `email` setting, or `to` in the
      config page); switch to the client's address once a real message has arrived.
- [ ] The domain's SPF record includes the host's mail servers (Hostinger:
      `include:_spf.mail.hostinger.com`), or the emails land in spam.
- [ ] Send a real message from a phone, as WhatsApp and as email. Check it arrives,
      check spam, and reply to it.
- [ ] The cron line is running (`hammer doctor`, or the host's cron log).
- [ ] With the circuit breaker on (send 11 test messages in an hour), the next batch
      arrives within 15 minutes. This shows that cron and the website use the same data
      folder.
- [ ] Set `dataDir` to a folder in the account's home, outside the website, if the
      host's temporary folder is shared with other accounts.

## Lessons from past builds

- **Name the data folder after the site, not the file's folder.** Slim Killer moves the
  website to a new folder with every publish. A data folder named after `__DIR__` would
  have left held messages behind at each publish. Found while building `cron:run`.
- **Fields before the timer.** A person who presses Send at once on an empty form must
  be told what's missing, not thanked by the bot timer. (monatemedia.com, November 2026)
- **A form field's class must not clash with the site's.** `ContactForm` uses
  `form-field`; the site already had a `.field` (the orange band). (monatemedia.com)
- **Hostinger has no `sodium`.** Plan any encryption around OpenSSL, or not at all.
  Held messages are not encrypted: a key kept on the same host would protect little.
