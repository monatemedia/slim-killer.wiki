# Choosing a host

Which hosting to point a client at, and what to check before moving a client's site.
The full list of what Slim Killer needs is on [[Host requirements]]; this page is the
short version and the hosts we know about.

## What to ask a host

A brochure site without the control panel runs anywhere: it is plain files. A site with
the control panel needs all five of these on the client's **shared hosting** package:

1. **SSH access** to the hosting account. A jailed shell (only the account's own
   folders, no root) is enough: `hammer` runs as the account's user.
2. **PHP 8.4 or newer**, for the website and on the command line.
3. **Cron every minute** (every 2 minutes is fine where that is the host's minimum), set in the control panel.
4. **Outgoing HTTPS** to `api.github.com` and `codeload.github.com`.
5. **`.htaccess` rewrites** (Apache with `mod_rewrite`, or LiteSpeed).

Git and Composer on the host are **not** needed: Slim Killer downloads builds over HTTPS,
and the `vendor` folder can be uploaded if there is no `composer` command.

A host is only **Works** after [[hammer doctor]] has passed there. Anything a host's
website or support says is a **claim** until then.

## South African hosts

| Host | Shared hosting | Status | What we know |
|---|---|---|---|
| Hostinger (Premium, shared) | SSH included | **Works** | Tested; see [[Host requirements]]. Not a South African company, but serves South African clients and is what Monate Media uses. |
| xneelo | SSH off by default; **on request** for shared Web Hosting | Claim | Only the main FTP user can log in over SSH. On a managed server the client can switch SSH on in the control panel. Source: xneelo help centre, "Enable SSH via the xneelo Control Panel". |
| Domains.co.za | "SSH access and WP-CLI", Git, cron, PHP version selector, LiteSpeed, cPanel | Claim | Their hosting page lists SSH under developer features but not which plans include it, and names PHP 8.3 as the default without mentioning 8.4. Ask before moving a client. |
| HostAfrica | SSH **on request** on all shared plans; cron included; DirectAdmin | Claim | PHP listed as "7.x - latest", 8.4 not named. Ask before moving a client. |
| Afrihost | Jailed SSH, PHP 8.4, outbound HTTPS, rewrites, LiteSpeed; cron every **2 minutes** at most | Claim | Confirmed in writing by Afrihost hosting support, 19 November 2026. Cron's 2-minute minimum is fine: the webhook fetches builds at once, and cron is only the safety net. Becomes **Works** once the doctor passes on a client's account. |

Recommendation for a new client who needs the control panel: **Hostinger**, until another
host has passed the doctor. For a client who wants to stay with a host on this list,
ask the host the five questions above, then run the doctor before the move.

When a host passes, or fails, update this table and add its notes to
[[Host requirements]] under "Tested hosts".
