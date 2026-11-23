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

## Setting it up for a client

Use the Gmail account the client opened for their services. The backups belong to the
client, in their own Drive.

### 1. A Google Cloud app in the client's account (once per client, about 10 minutes)

1. Sign in to [console.cloud.google.com](https://console.cloud.google.com) as the
   client's Gmail account, and make a project, for example "Acme website".
2. **APIs and services, Library:** find **Google Drive API** and choose **Enable**.
3. **Google Auth Platform** (OAuth consent screen): give the app a name ("Acme
   website"), the client's Gmail as the support and contact email, and **External** as
   the audience.
4. **Audience: choose Publish app**, so it says **In production**. This step matters: an
   app left in **Testing** has its connection expire after 7 days, and backups stop
   reaching Drive. `drive.file` needs no review by Google to publish.
5. **Clients, Create client:** type **Desktop app**, any name. Copy the **Client ID** and
   **Client secret**.

### 2. On the host

1. Add both to `.env`, next to the other settings:

   ```
   GOOGLE_CLIENT_ID="…"
   GOOGLE_CLIENT_SECRET="…"
   ```

   The secret is a secret: it stays in `.env`, never in git or a message.
2. Run `php hammer backup:connect`. It prints a link.
3. Open the link in a browser **signed in to the client's Gmail**, and choose **Allow**.
   If Google warns that it hasn't verified the app, it's the client's own app: choose
   Advanced, then continue.
4. The browser then fails to load a page at `127.0.0.1`. That's expected. Copy the whole
   address from the address bar, and within a few minutes run:

   ```
   php hammer backup:connect --code="<the address>"
   ```

5. Run `php hammer backup:key`. It adds `BACKUP_KEY` to `.env` and shows it once.
   **Save it in your password manager**, under the client's website, before anything
   else. Don't paste it into a chat, an email or a screenshot.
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
