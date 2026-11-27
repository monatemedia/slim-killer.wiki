# GitHub for a client site

A client's website lives in **the client's own GitHub organization**, with you as a second
owner. The website's history, its content and its photos belong to the business: if you
ever part ways, nothing has to be handed back, and nothing depends on your account.

## Why an organization, not the client's own account

On a personal account you could only be a *collaborator*, and collaborators can't change a
repository's settings or secrets. You need both: the build's webhook secret, the
`SITE_URL` variable, Dependabot, rules for the main branch. In a free organization the
client's account owns it and yours is a second **owner**, so you can do all of that and
they stay in charge.

Two owners also means a lost phone doesn't lock the website away: if the client loses
their two-factor and their recovery codes, you can still reach the repository, and the
other way round.

## 1. The client's GitHub account

If the client has none, they open one with the business Gmail ([[Starting a client project]],
step 1), with a long, unique password. The client's account doesn't push code (the panel's
token comes from yours), so GitHub may never ask it for **two-factor sign-in**. If it does,
or the client wants it, set it up with them, on their phone (an authenticator app or a
passkey), and keep the recovery codes where they keep the Gmail's.

## 2. The organization

Signed in as the client, on github.com:

1. **+** (top right) → **New organization** → **Free**.
2. Name it after the business, for example `acme-tours`. Organization and account names
   share one list on GitHub, so if the client's own account already has the business
   name, add a word: `acme-tours-website`. Only the repository's address shows it.
   Contact email: the business Gmail. "This organization belongs to: **My personal
   account**".
3. The next screen invites members: add your own GitHub account and **Complete setup**.
   It invites you as an ordinary member. Accept the invitation from your account (the
   email, or the organization's page), and untick **Ask for a GitHub Copilot seat**: a
   seat is paid, and the request would go to the client.
4. Back in the client's account: **People**, the **⋯** next to your account, **Change
   role → Owner**.
5. Optional: **Settings → Authentication security → Require two-factor authentication**.
   Requiring it doesn't make anyone able to help anyone else back in: each person's way
   back after a lost phone is their own recovery codes, and nobody, not even another owner,
   can reset someone else's two-factor. What protects the website is the second owner: if
   either account is lost, the other still owns everything. So the requirement is a
   judgement call. If you turn it on, leave **Only allow secure two-factor methods**
   ticked (an authenticator app, a passkey, a security key or the GitHub app; text
   messages don't count), and only save once the page no longer warns that members are
   missing it: anyone it counts loses access until they fix it. If you leave it off, give
   the client's account a long, unique password, and keep your own account's two-factor
   and recovery codes in order: GitHub requires two-factor of anyone who pushes code.

## 3. The repository

Built under your own account first? Move it rather than copying it: history, branches and
settings come along, and GitHub forwards the old address.

1. In the repository: **Settings → General → Danger Zone → Transfer**, to the organization.
2. On your computer, point the copy at the new address:

   ```sh
   git remote set-url origin git@github.com:acme-tours/acme-tours-website.git
   ```

3. In the moved repository, **Settings → Advanced Security**: switch on **Dependabot
   alerts** (on a private repository, secret scanning is a paid extra; the secrets live in
   GitHub's secrets store and the server's `.env`, never in the repository).
4. Rules for `main` (**Settings → Rules → Rulesets**) are only enforced on a public
   repository or a paid plan; on a free organization's private repository GitHub lets you
   write one but doesn't apply it. So skip it. The safety net is the copies: every clone
   holds the whole history, so if `main` were ever rewritten or deleted, push it back from
   your copy (`git push --force origin main` after checking it). Run `git fetch` on the
   project now and then so your copy stays recent.

## 4. The panel's token

The control panel saves to the repository and fetches builds with one **fine-grained
token** ([[Installing on a new host]], step 8):

- **Resource owner:** the organization. **Repository access:** only this repository.
- **Permissions:** Contents **read and write**, Actions **read**. Nothing else; in
  particular not **Workflows**, so the token can't change how the site is built.
- **Expiration:** no expiration is fine for this token. Made from your account (you look
  after the site); if you part ways, the client or the next developer makes a new one and
  puts it in `.env`.

A new organization caps fine-grained tokens at 366 days and wants each one approved. Before
you make the token, open the organization's **Settings → Personal access tokens**: under
**Set maximum lifetimes**, untick **Fine-grained personal access tokens must expire** and
save. Leave **Require administrator approval** on: after generating the token, approve it
yourself under **Personal access tokens → Pending requests** (you're an owner).

**Why no expiration is acceptable here:** the token can only add commits to one website's
repository. A leaked token could publish unwanted changes to the website, which show in
the history and are undone by reverting. It could also rewrite or delete `main`, since a
free private repository has no enforced rules, but your copy holds the history to put it
back. It can't change the build (no Workflows) or reach anything else. It lives in `.env` on the server, outside
the website's folder, where anyone able to read it could change the website anyway. An
expiring token mainly adds a day when saving stops. If the server or the `.env` file is
ever exposed, revoke the token at once on GitHub and make a new one.

## Moving a site that already publishes from somewhere else

Before the switch, list everything the old site's publishing depends on, and switch each
off once the new site is live: the host's own Git deployment (on Hostinger: **Websites →
Advanced → Git**), any deploy key or GitHub access it uses, the client's access to the old
repository, and redirects set in the host's control panel (Slim Killer's `redirects` take
over; check them first). Then **archive** the old repository on GitHub (**Settings →
General → Archive**): read-only, kept.

