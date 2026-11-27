# Email

Slim Killer sends a few emails: the morning visit report, [[Alerts]], and welcome links
when someone is added. They come from `MAIL_FROM`, a mailbox on the website's own domain,
such as `website@example.com`.

## Two ways to send

**Through the website's own mailbox (recommended).** Slim Killer signs in to the
mailbox's mail server (SMTP) and sends from there. The mail provider signs each email
for the website's domain (DKIM), so it passes DMARC, and mail apps trust it.

**Through the host's `mail()` (when SMTP isn't set).** It works, but the host relays the
email under its own name (on Hostinger, `srv…main-hosting.eu`). It isn't signed for the
website's domain, so DMARC fails. With the domain's DMARC at `p=none` it's still
delivered. Tighten DMARC to `quarantine` or `reject`, and these emails go to spam or
vanish.

## Setting up SMTP

In `.env`, for a Titan mailbox (Hostinger's business email):

```
MAIL_FROM="website@example.com"
SMTP_HOST="smtp.titan.email"
SMTP_PORT="465"
SMTP_USER=""
SMTP_PASSWORD="…"
```

- `SMTP_USER` empty means the mailbox in `MAIL_FROM`.
- Port `465` is encrypted from the start; `587` starts encryption with STARTTLS. Slim
  Killer handles either, and always checks the server's certificate.
- **The password is a secret.** It stays in `.env` on the server, and in your password
  manager under the client's website. It's never printed, and error messages never
  include it.

Then check it:

```
php hammer doctor
php hammer alerts:test
```

The doctor signs in and out again without sending anything. It shows
**Email goes through smtp.titan.email** (PASS) or says why it can't (FAIL).
`alerts:test` sends a real email. Open it, and in the email's details ("Show original"
or "View source") look for `dkim=pass` and `dmarc=pass`.

## Other mail providers

**Hostinger Email** (MX `mx1.hostinger.com`): `SMTP_HOST="smtp.hostinger.com"`, port 465.
Which provider a domain uses is in its MX records: check the DNS zone, not the web host.

Any other provider with SMTP works: Google Workspace (`smtp.gmail.com`, 587, with an app
password), Microsoft 365 (`smtp.office365.com`, 587), Zoho (`smtp.zoho.com`, 465).
Check the provider's own page for the address and port.

## Once SMTP works

The domain's DMARC can go from `p=none` to `p=quarantine`, so others can't send email
pretending to be the website. Do it only after a week of reports showing everything
from the domain passes, including the contact form's messages.
