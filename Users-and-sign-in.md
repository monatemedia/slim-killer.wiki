# Users and sign in

Everyone who uses the control panel has their own account and their own two-factor.
No shared logins.

## Roles

| Role | Who | |
|---|---|---|
| **Site owner** | The client. | Edits their own site. |
| **Administrator** | Monate Media. | Looks after the site, updates and recovery. |

`hammer install` makes the first user an administrator. `user:create` makes site owners
unless told otherwise.

## People, in the panel

**People** on the dashboard lists everyone who can use the control panel, with when they
last signed in, or whether their welcome link is still waiting. From there:

- **Add someone:** name, email address and, for administrators, the role. They get a
  welcome link by email. It is also shown once on the page, to send by WhatsApp if the
  email doesn't arrive.
- **Reset someone:** for a forgotten password or a lost phone. The same as
  `hammer user:reset`, with the new welcome link sent the same way.
- **Remove someone:** the account goes and they're signed out at once. What they changed
  on the website stays, and the audit log keeps what they did.

| Who | Can add, reset and remove |
|---|---|
| **Administrator** | anyone |
| **Site owner** | site owners |

Nobody resets or removes themself, so a site always keeps an administrator. Each step asks
first. Without `MAIL_FROM` nothing is emailed: send the link shown on the page.

## Welcome links: nobody types a password on the server

Accounts never start with a password. `install`, `user:create` and `user:reset` print a
**welcome link** instead. The person opens it, chooses their own password, and sets up
two-factor. So:

- shared hosts, which cannot hide a password typed on the command line, never see one;
- Monate Media never knows a client's password;
- a link works for **72 hours**, once, and a newer link replaces an older one.

```sh
php hammer user:create --email=client@example.com --name="Client Name"
php hammer user:create --email=colleague@monatemedia.com --name="Colleague" --role=admin
```

Send the link it prints to the person, by whatever channel you trust.

## Signing in

1. **Email address and password.** At least 12 characters. A few words in a row works well.
   A password that has turned up in a data breach is refused, however long it is (see
   below).
2. **A six-digit code** from an authenticator app on their phone. Or, without the phone,
   one of their **recovery codes**, typed in the same box.

### Setting up two-factor (first sign-in)

Two-factor is required for everyone, so the first sign-in sets it up:

1. Open **Google Authenticator** (free for iPhone and Android). Any other authenticator
   app works too.
2. In the app, tap **+** → **Scan a QR code**, and scan the code on the page.
   Scan from inside the app, not with the phone's camera: on an iPhone the camera offers
   to save the code in Passwords instead (which also works, if the person prefers it).
   No camera? **Enter a setup key** and type the key shown under the QR code.
3. Type the six-digit code the app shows.

The page then shows **eight recovery codes**, once. **Download** saves them as a text
file. Each signs in once, in place of the six-digit code.

## An email for a new browser, or a recovery code

Each person gets an email when **their** account signs in:

- **from a browser it hasn't used before**, with when, which browser ("Chrome on
  Windows", "Safari on an iPhone") and the IP address;
- **with a recovery code**, every time, even from a known browser, with how many codes are
  left. A recovery code means the phone wasn't used.

The email goes to that person only, never to the administrator. If it wasn't them, it
says to ask for a reset straight away (`hammer user:reset`, below).

- The browser an account was set up in is known from the start: no email for it.
- Signing out and in again from a known browser stays quiet.
- A browser is known by a random value in its own cookie (`sk_browser`, kept 400 days,
  only a hash stored on the server). A browser whose cookies were cleared, or a private
  window, counts as new.
- The email is sent after the page has loaded, so signing in isn't kept waiting. Without
  `MAIL_FROM` nothing is sent.

## Your own password

- **Change it** on **Preferences**, after typing the current one. Your other devices are
  signed out, and you get an email saying the password changed.
- **Forgot it?** "Forgot your password?" on the sign-in page emails a link to choose a
  new one. It works for an hour, once, and the code from the authenticator app is still
  asked afterwards: an email alone never signs anyone in. The page answers the same
  whether or not an address has an account, and sends at most three links an hour to
  one address.
- **Not one of your last three.** However a password is set (welcome link,
  forgot-password link, Preferences), it can't be one of the person's last three. A
  reset doesn't clear this.

## If your codes may have been seen

| What may have been seen | What to do |
|---|---|
| A six-digit code | Nothing: it changes every 30 seconds and works once. Change the password if you're worried. |
| The recovery codes | **Preferences → Two-factor → Make new recovery codes.** The old ones stop working. |
| The setup key or QR code, or you have a new phone | **Preferences → Two-factor → Set up two-factor again.** Scan the new code and type a code from it; only then does the old app stop working. New recovery codes come with it, and your other devices are signed out. |
| The phone is lost or stolen | Ask for a reset (People page, or `hammer user:reset`). |

Both Preferences options ask for the password and a code from the app in use now, so a
stolen password, or a browser left signed in, can't replace two-factor. Each sends the
person an email and goes in the audit log.

## Passwords found in data breaches

When someone chooses a password from a welcome link, Slim Killer asks
[Have I Been Pwned](https://haveibeenpwned.com/Passwords) whether it has turned up in a
data breach. Attackers try those passwords first, so a match is refused with how many
times it was seen.

The password never leaves the server. Only the first five characters of its SHA-1 hash
are sent (the "k-anonymity" range API); the service answers with every leaked hash that
starts the same way, padded to a similar size, and the match is made on the server.

If the service can't be reached (it allows 5 seconds), the check is skipped rather than
locking anyone out, and `breach_check_skipped` is written to the audit log. The
12-character rule still applies.

## Lost phone

A lost phone needs a reset: from the People page, or on the server:

```sh
php hammer user:reset --email=client@example.com
```

This clears the password, two-factor and recovery codes, forgets their browsers, signs
the person out everywhere, and prints a new welcome link. They start again from the welcome page.
Remind them to delete the old entry from their authenticator app.

## What keeps it safe

- **Passwords** are stored with Argon2id (bcrypt on a PHP without it).
- **Codes** cannot be used twice; recovery codes are single-use and stored as hashes.
- **Guessing is slowed down:** five wrong passwords for one address, or twenty from one
  IP address, or five wrong codes, means a 15-minute wait.
- **Sessions** live in the database, get a new token at every sign-in, and end after two
  hours without activity or twelve hours in all. Only a hash of the cookie is stored.
- **Every form** carries a token, so another website cannot act for someone signed in.
- **The pages** run under a strict Content Security Policy: no inline scripts or styles,
  nothing from other sites.
- **An audit log** records sign-ins, sign-ins from a new browser, failed sign-ins,
  password and two-factor changes, people added, reset and removed, and forgot-password
  requests.

## Other commands

```sh
php hammer migrate     # bring the database up to date (install does this too)
```
