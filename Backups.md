# Backups

The website's content is safe in its GitHub repository already. What isn't there is the
control panel's database: the people who can sign in, their two-factor settings, the
audit log and the visit counter's numbers. Slim Killer backs that up every day.

- **Every day after 02:00** (the site's time zone), cron makes a backup. SQLite makes the
  copy itself, so a visit counted halfway through can't damage it. Each copy is checked
  before it's kept, then gzipped: `backup-2026-11-24-0215.sqlite.gz`.
- **This server keeps the last 7**, in `storage/backups/`, for a quick undo.
- **The site's own Google Drive keeps the last 731** (two years), in one folder in its
  root, "Website backups". That copy survives if the hosting account is lost.
- **The copy on Google Drive is encrypted** (AES-256) with the site's `BACKUP_KEY`. The
  backups hold password hashes and two-factor secrets, and more than one person can open
  that Drive. Without the key, the file is unreadable. The copies on the server aren't
  encrypted: the key is on the server too.
- **Each upload is checked** against Google's own checksum of what arrived.
- **Slim Killer sees only its own files** in that Drive (Google's `drive.file`
  permission), never anything else.

If a backup doesn't reach Google Drive, cron sends the same one again the next hour.
`hammer doctor` warns when backups stop, or when they stay on the server only.

## Do you need them?

Backups are on by default, and we recommend them. But no page depends on them: the
website can always be rebuilt without the database.

**What's safe without a backup:** every page, every photo and every change ever saved
(they're in the site's GitHub repository), the built website (its `dist` branch), and
Slim Killer itself (a tagged release). A new host is set up from those alone.

**What's in the database, and lost without a backup:**

- **The people who sign in to the panel**, with their passwords and two-factor. After a
  rebuild, `hammer install` makes the owner's account again, and everyone else gets a
  new welcome link.
- **The visit history:** the Visits page and the morning reports start over.
- **The audit log** (who signed in, what changed in the panel, from where).

If that's an acceptable loss for a site, turn backups off in `.env`:

```
BACKUPS="off"
```

Cron then makes none, and `hammer doctor` shows an INFO line saying what's at stake,
instead of a warning. Remove the line, or leave it empty, to turn them on again.

## Setting it up for a client

Use the Gmail account the client opened for their services. The backups belong to the
client, in their own Drive.

### 1. A Google Cloud app in the client's account (once per client, about 10 minutes)

1. Sign in to [console.cloud.google.com](https://console.cloud.google.com) as the
   client's Gmail account. The first time, Google asks for the country and the terms.
   **Choose the project before anything else.** A new Gmail account often has one
   already, "My First Project", made by Google: open **Select a project** and choose
   the **All** tab (the Recent tab can look empty). Use that one and rename it under
   **IAM and admin, Settings** ("Acme website"), or choose **New project**. A new
   project isn't selected after Create: choose it from the notification or the picker.
   Check the top bar shows its name before going on. Its ID is made by Google and can
   differ from what the form showed, so never type a project ID into a link.
2. **APIs and services, Library:** find **Google Drive API** and choose **Enable**. With
   no project chosen, Google quietly enables it in "My First Project" instead.
3. **Google Auth Platform, Get started:** four short parts. App name ("Acme website")
   and the client's Gmail as the support email; **External** as the audience; the
   client's Gmail as the contact email; tick the agreement, then **Create**.
4. **Branding:** add the website's address as the **App home page**, its privacy page as
   the **Privacy policy link**, and the bare domain under **Authorised domains**. Leave
   the logo empty: a logo makes Google review the app first. Save.
5. **Audience: choose Publish app**, so it says **In production**. Until Branding is
   complete the button is greyed out. Google's dialog mentions verification: an app
   that asks only for `drive.file` doesn't need it, so confirm. This step matters: an
   app left in **Testing** has its connection expire after 7 days, and backups stop
   reaching Drive. `drive.file` needs no review by Google to publish.
6. **Data Access, Add or remove scopes:** filter on `drive.file`, tick
   `.../auth/drive.file`, **Update**, then **Save** at the bottom of the page. It's the
   only permission the backups need, and it shows under "non-sensitive scopes".
7. **Clients, Create client:** type **Desktop app**, name "Slim Killer backups". **Leave
   the dialog with the Client ID and Client secret open** until both are on the host:
   Google may not show the secret again.

### 2. On the host

1. Add both to `.env`. This line, run in the Slim Killer folder, asks for the Client ID
   and then the secret (hidden as you paste), and replaces any earlier ones:

   ```
   sed -i '/^GOOGLE_CLIENT_ID=/d;/^GOOGLE_CLIENT_SECRET=/d' .env && { [ -z "$(tail -c1 .env)" ] || echo >> .env; } && read -rp "Client ID: " GID && read -rsp "Client secret (hidden): " GSECRET && echo && printf 'GOOGLE_CLIENT_ID="%s"\nGOOGLE_CLIENT_SECRET="%s"\n' "$GID" "$GSECRET" >> .env && unset GID GSECRET && grep -o '^GOOGLE_CLIENT_[A-Z]*' .env
   ```

   The secret is a secret: it stays in `.env`, never in git or a message. Close
   Google's dialog once it's saved.
2. Run `php hammer backup:connect`. It prints a link.
3. Open the link in a browser **signed in to the client's Gmail**. Google shows "Choose
   an account" (choose the client's), then what the app may do: "only the specific
   Google Drive files you use with this app". Choose **Continue**. An app in production
   asking only for `drive.file` gets no "unverified app" warning; if one appears, it's
   the client's own app: choose Advanced, then continue.
4. The browser then fails to load a page at `127.0.0.1` ("Unable to connect"). That's
   expected.

   > **IMPORTANT: copy the address the browser landed on, not the link you opened.**
   > After you choose Continue, the address bar changes to one starting
   > `http://127.0.0.1:53682/?state=…`, with `code=` in it. That's the one. Click in the
   > address bar, press Ctrl+A, then Ctrl+C.

   Within a few minutes, run this line and paste the address at its prompt:

   ```
   read -rp "Paste the 127.0.0.1 address: " ADDR && php hammer backup:connect --code="$ADDR"; unset ADDR
   ```

   It says "Connected." Don't paste the address on its own at the shell prompt: its `&`
   signs split it into background jobs, nothing reaches Google, and the code is left in
   the shell's history (`history -c` clears it). The code works once: if it fails, run
   `php hammer backup:connect` again for a new link.

5. Run `php hammer backup:key`. It adds `BACKUP_KEY` to `.env` and shows it once.
   **Save it in your password manager**, under the client's website, before anything
   else, and check it pasted whole. Then run `clear` so it isn't left on screen. Don't
   paste it into a chat, an email or a screenshot.
6. Run `php hammer backup` to send the first one, then `php hammer backup:check` to
   test-restore it. Both should say so in green.

Google gives the site a refresh token, kept in `storage/google-drive.json`, outside the
web root and readable only by the site's own user. To connect again (a new Gmail
password can revoke it), run steps 2 to 4 again.

## The commands

| Command | What it does |
|---|---|
| `hammer backup` | A backup now, here and to Google Drive (before an update, say) |
| `hammer backup:check` | The test restore: fetches the newest backup from Google Drive, opens it in a temporary copy, checks it, and says what's in it ("2 people, 31 days of visits") |
| `hammer backup:restore` | Lists the backups here and on Google Drive |
| `hammer backup:key` | Makes `BACKUP_KEY` and adds it to `.env`, once. It never replaces a key |
| `hammer backup:restore <name> --yes` | Puts that backup back as the database, after checking it. The database as it was is kept first, as `storage/backups/before-restore-….sqlite` |

A restore loses everything since that backup: people added, passwords changed, visits
counted. Anyone signed in since then signs in again.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | empty | The Desktop app client above. Empty: backups stay on the server |
| `BACKUP_FOLDER` | `Website backups` | The folder in the root of the Drive |
| `BACKUPS_KEPT` | `731` | How many the folder keeps; the oldest go first |
| `BACKUP_KEY` | empty | Encrypts the copies on Google Drive. Without it, nothing is sent there |

## The key

The key is the only way to open the backups on Google Drive. Keep it in two places: the
server's `.env`, and your password manager. If the server is lost, the password manager
copy is the one that matters.

Never change the key on a site that has backups: the old ones open only with the key
they were made with. `hammer backup:key` refuses to replace one for that reason. A
restore with the wrong key says so plainly, rather than calling the backup damaged.

We use AES-256-GCM through PHP's `openssl`, on every host. `sodium` would do as well,
but Hostinger's PHP doesn't have it, and one format everywhere means a backup made on
one host always opens on another.

A backup is a few hundred kilobytes, so 731 of them fit easily in a free Google
account's 15 GB.

## Moving to a new host

1. Install Slim Killer on the new host ([[Installing on a new host]]), with the same
   `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, and the same `BACKUP_KEY` from your
   password manager.
2. Run `php hammer backup:connect` and its second step.
3. Run `php hammer backup:restore` to list the backups, then
   `php hammer backup:restore <the newest> --yes`.
