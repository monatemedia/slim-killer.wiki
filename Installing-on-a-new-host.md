# Installing on a new host

From an empty hosting account to a passing [[hammer doctor]] and your own account in the
control panel. This page grows as Slim Killer does.

You need SSH access to the hosting account (on Hostinger: hPanel → Advanced → SSH
Access shows the host, port and user).

## 1. Put Slim Killer outside the web root

The web root is the folder your domain serves, often `public_html`. Slim Killer's code
goes **next to** it, never inside it.

```sh
ssh -p <port> <user>@<host>
cd ~
git clone https://github.com/monatemedia/slim-killer.git
cd slim-killer
git checkout v0.2.1
```

A website always runs a released version (a tag such as `v0.1.0`), never `main`. The
newest version and what changed are in the [changelog](https://github.com/monatemedia/slim-killer/blob/main/CHANGELOG.md).
Git says "detached HEAD" after the checkout: that is expected.

## 2. Install the dependencies

```sh
composer install --no-dev
```

If the host has no `composer` command, install the dependencies on your own computer and
upload the `vendor` folder too.

## 3. Find the right PHP

Run hammer with the plain `php` command first:

```sh
php hammer doctor
```

If the command line's PHP is too old, hammer says so straight away and prints the full
path of a newer PHP it found on the server. Use that path from now on, for example:

```sh
/opt/alt/php84/usr/bin/php hammer doctor
```

Then make `hammer` work on its own, with that PHP, from any folder:

```sh
/opt/alt/php84/usr/bin/php hammer shortcut
source ~/.bashrc
```

It writes `~/bin/hammer`, a three-line script that runs Slim Killer with the PHP you
started it with, and adds `~/bin` to the PATH (one marked line) in `~/.bashrc` and in
the file an SSH sign-in reads (`~/.bash_profile`, or `~/.profile` on hosts without one), so
it still works the next time you sign in. From now
on it's just `hammer doctor`, and every hint Slim Killer prints says it that way too. Run
`hammer shortcut` again if the host's PHP changes. Cron keeps its own full line (step 5).

## 4. Check the website too

The website can run a different PHP from the command line, and only a real web request
shows whether rewrites work. Give the doctor your site's address and the folder it is
served from:

```sh
/opt/alt/php84/usr/bin/php hammer doctor --url=https://example.com --webroot=~/domains/example.com/public_html
```

The doctor places a temporary folder in the web root for a few seconds, asks your
website about itself, and deletes the folder again.

## 5. Add the cron job

The doctor prints the exact line under "Cron has not run yet". Add it in your host's
control panel as a custom cron job that runs every minute (`* * * * *`). It is the only
cron job Slim Killer needs: `hammer cron:run` does everything that runs on a timer. On Hostinger:
Websites → your site → Advanced → Cron Jobs → Custom, with every field set to "Every …".

Wait two minutes and run the doctor again: the cron line should now be **PASS**.

## 6. Fix what the doctor reports

Every **FAIL** line comes with a hint. **WARN** lines mean Slim Killer works, with a
limitation or an accepted alternative (see [[Host requirements]]). When the last line
says "Ready for Slim Killer", the host is ready.

`php hammer setup:link` gives a private link to the **setup page**, which shows the same
report in a browser (see [[hammer doctor#the-setup-page]]).

## 7. Install

```sh
/opt/alt/php84/usr/bin/php hammer install \
    --url=https://example.com \
    --email=you@example.com \
    --name="Your Name" \
    --site-name="Example Company"
```

This:

- writes the site's settings to `.env` (see below), never overwriting a value already there;
- creates the SQLite database in `storage/`;
- creates your account, as an **administrator**;
- prints a **welcome link**, valid for 72 hours.

Open the link, choose a password and set up two-factor with your phone. From then on,
`/cp/` is the sign-in page. To add the client, see [[Users and sign in]].

Running `install` again on an installed site changes nothing and says so.

## 8. Connect saving and publishing

Saving commits to the site's GitHub repository; publishing fetches the built site from
its `dist` branch. Both use one **fine-grained token** on that one repository, with
**Contents: read and write** and **Actions: read** (Actions lets the panel show how far
a publish has got), and nothing else. How to make it, and why it can be left without an
expiry date, is on [[GitHub for a client site]]. Make a webhook secret too:

```sh
/opt/alt/php84/usr/bin/php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
```

Put these in `.env` (see the table below): `GITHUB_REPOSITORY`, `GITHUB_TOKEN`,
`WEB_ROOT` and `WEBHOOK_SECRET`. Type the token and secret in with an editor or a hidden
prompt (`read -rs`), never as part of a command that lands in your shell history.

In the site's repository on GitHub (Settings → Secrets and variables → Actions):

- secret `SLIM_KILLER_WEBHOOK_SECRET`: the same value as `WEBHOOK_SECRET`;
- variable `SITE_URL`: the website's address, for example `https://example.com`.

Then set up the web root and put the website in place:

```sh
/opt/alt/php84/usr/bin/php hammer web:install
/opt/alt/php84/usr/bin/php hammer deploy:fetch
```

`web:install` moves an existing `.htaccess` aside (as `.htaccess.before-slim-killer`)
rather than overwriting it. Run it again after every Slim Killer update.

There is no second cron job: every five minutes, the cron line from step 5 checks for a
build whose webhook call was missed.

To check: save a small change in `/cp`. The panel shows **Saved → Building → Going live
→ Live**; the website changes a few seconds after the build finishes. If the build's
"Tell the website a build is ready" step says anything other than "The website answered
202", cron still publishes it within five minutes.

To go back to the previous version of the website:

```sh
/opt/alt/php84/usr/bin/php hammer deploy:rollback
```

## Settings in `.env`

`.env` sits next to `hammer`, outside the web root. `install` writes it; you can also
copy `.env.example` and edit it by hand.

| Setting | What it is | Example |
|---|---|---|
| `APP_URL` | The website's address, used in the links `hammer` prints. | `https://example.com` |
| `APP_NAME` | The site's own name. Authenticator apps show it next to the six-digit code, and it heads the downloaded recovery codes. Without it: "Slim Killer". | `Example Company` |
| `GITHUB_REPOSITORY` | The site's repository, `owner/name`. | `example/example-site` |
| `GITHUB_BRANCH` | The branch saves go to. | `main` |
| `GITHUB_TOKEN` | The fine-grained token (step 8). Never commit it. | |
| `GITHUB_CONTENT_FOLDER` | The folder in the repository that holds the content. | `content` |
| `WEB_ROOT` | The folder the website is served from. | `~/domains/example.com/public_html` |
| `APP_ENV` | Where this runs: `local` (a developer's computer), `staging` (a test copy, hidden from search engines; run `web:install` after changing it) or `production` (the live website, and the doctor is strict). Replaces `LOCAL_WEBSITE` and `HIDE_FROM_SEARCH`, which still work while it's empty. | `production` |
| `MAIL_FROM` | The mailbox Slim Killer sends email from. It must be on the website's own domain, or the host may refuse it. | `website@example.com` |
| `VISIT_REPORT_TO` | Who gets the [[visit report|Visit-counter#the-daily-email]] every morning. Empty: no report. | `owner@example.com` |
| `VISIT_EVENTS_MONTHS` | How many months the visit counter keeps single events. Empty keeps them for good; the daily totals are always kept. Set `25` for a site that must follow France's rules. | |
| `TIMEZONE` | The business's time zone. The [[visit counter|Visit-counter]]'s days start at midnight here. Empty means UTC. | `Africa/Johannesburg` |
| `WEBHOOK_SECRET` | Signs "a build is ready". The same value as the repository's `SLIM_KILLER_WEBHOOK_SECRET`. Empty turns the webhook off; cron still publishes. | |

> `APP_NAME` is in place but has not yet been tried on a client site; that happens with
> the first pilot site.

## Updating Slim Killer

You'll hear when there's something to update: from `v0.9.0`, `hammer doctor` warns "Slim
Killer v0.9.0 is out", and the dashboard shows administrators the same. Cron asks GitHub
once a day.

Read the [changelog](https://github.com/monatemedia/slim-killer/blob/main/CHANGELOG.md)
from the version the website runs up to the new one first. While versions start with `0`,
a minor version may ask for a change; the changelog says what.

```sh
cd ~/slim-killer
git describe --tags            # the version it runs now
git fetch --tags
git checkout v0.3.0            # the new version
composer install --no-dev
php hammer migrate
php hammer web:install
php hammer doctor
```

If the host has a CDN (Hostinger's is on by default), flush its cache after updating, in
the hosting control panel. From `v0.2.1` the website's own scripts (`visits.js`, the
website bar) are only kept for five minutes, so this matters less; before that, the CDN
and browsers could keep an old copy for a week. Someone signed in who still sees the old
behaviour can press Ctrl+F5 on the website.

To go back, check out the old tag and run the same commands. `migrate` only ever adds
to the database, so the old version still reads it.
