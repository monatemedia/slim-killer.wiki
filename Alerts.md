# Alerts

When something stops working, Slim Killer sends one email. When it works again, it sends
one more. Never an email a minute.

## What sends an email

| What | When | Why that long |
|---|---|---|
| A cron job (the backup, fetching builds, the visit report, adding up visits, held contact messages) | It fails **twice in a row** | Once can be a passing hiccup, such as GitHub being slow for a minute |
| Cron itself | It hasn't run for **15 minutes** | Backups, publishing and the morning report all wait for it |
| A build on GitHub | It fails, **at once** | The change is saved, but the website stays as it was |

Each email says what stopped, since when, what went wrong in its own words, and what to
do. The "works again" email says when it stopped and when it came back.

**How cron's silence is noticed:** cron can't report that it has stopped, so the website
notices. Each time a visitor opens a page, after the visitor has been answered, Slim
Killer looks at when cron last ran. A website with no visitors for hours only notices
when the next one comes.

**How a failed build is noticed:** the control panel sees it while someone is waiting
for a change to go live. A build that fails with nobody watching is noticed the next time
someone saves.

## Who gets them

Each person chooses in **Preferences → Emails**: "Email me when something stops working".
**Administrators start with it on**, site owners with it off. Alerts go from `MAIL_FROM`,
like the visit report.

While nobody has it on, alerts go to `ALERTS_TO` in `.env`, or to `VISIT_REPORT_TO` when
that is empty.

Try it:

```
php hammer alerts:test
```

It sends a test alert. Check that it arrives, and not in spam.

## When the mailbox itself fails

Alerts go through the site's mailbox (SMTP, [[Email]]) like everything else. If that
fails (a changed password, a suspended mailbox, the mail server down), an alert isn't
lost with it: Slim Killer sends it again through the host's own mail, and the alert
starts with a note that email through the mailbox isn't working, and why. Until that's
fixed the visit report and the contact form can't send either, so fix it first: check
`SMTP_PASSWORD` in `.env` and the mailbox, then `hammer alerts:test`.

The host's mail passes DMARC as long as the domain's SPF record includes the host (it
does on Hostinger), so the note usually reaches the inbox.

## In hammer doctor

- **Alerts: PASS** says where alerts go, and that nothing has stopped working.
- **A WARN line for each problem** that isn't fixed yet. It clears itself once that thing
  works again.
- **"Alerts go nowhere" (WARN)** when there's nobody to email, or no `MAIL_FROM`.
  Problems are still noted, and the doctor still shows them.

What has been emailed is kept in `storage/alerts.json`.
