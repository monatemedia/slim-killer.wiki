# Installing on a new host

From an empty hosting account to a passing [[hammer doctor]]. The control panel itself
is not built yet; this page grows with it.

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
```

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
control panel as a custom cron job that runs every minute (`* * * * *`). On Hostinger:
Websites → your site → Advanced → Cron Jobs → Custom, with every field set to "Every …".

Wait two minutes and run the doctor again: the cron line should now be **PASS**.

## 6. Fix what the doctor reports

Every **FAIL** line comes with a hint. **WARN** lines mean Slim Killer works, with a
limitation or an accepted alternative (see [[Host requirements]]). When the last line
says "Ready for Slim Killer", the host is ready.
