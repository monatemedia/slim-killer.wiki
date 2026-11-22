# Slim Killer's rules

> **Status: living list.** Six product-and-security rules specific to Slim Killer,
> *in addition to* the twelve engineering rules in the [[Build philosophy]] (six from
> OOP, six from DDD). Drawn from building the product and from the November 2026
> Hostinger compromise. Keep this list to six: when a seventh wants in, it has to earn
> its place by retiring or merging a weaker one.
>
> **Revised for v0.1.1 (23 November 2026).** Rule 1 now matches what visitors can
> really reach (the visit counter and the contact form are small doors of their own).
> The old rules 4 ("one tenant, one boundary") and 5 ("secrets are scoped, short-lived
> and out of the web root") are merged into rule 4, both being about how far one
> mistake can spread. That freed a place for rule 6, "collect the least, keep it the
> shortest", which the visit counter and the contact form already follow.
>
> On the cover page (`public/index.php`) these six are numbered 13 to 18, after the
> twelve engineering rules.

**1. Static to the world.**
Every page a visitor sees is a file built ahead of time. Visitors can send exactly two
things: a visit count and a contact form, each to a small single-purpose script that
checks everything it receives and keeps as little as it can. Everything else that runs
on the server sits behind the control panel's sign-in, apart from GitHub's signed
"build ready" message, which is refused without the shared secret.

**2. A login edits content, never runs code.**
Signing in to `/cp` allows content changes only: never running files, never changing
site code, never reaching the host. A stolen login must be a vandalism problem, not a
compromise. Two-factor is required for everyone, and passwords found in data breaches
are refused.

**3. The repository is the truth; the host is a cache.**
Every change is a commit, every mistake is a revert, every deploy is the host fetching
a built release. Nothing authoritative lives only on the server.

**4. Keep every blast radius small.**
One client per trust boundary (hosting account, Linux user or container), one
repository per token, and secrets (`.env`, the database, keys) outside the web root
where no address can reach them. Tokens are scoped to the least they need and renewed
before they expire.

**5. Assume instant discovery.**
A site is public the moment it has a TLS certificate (Certificate Transparency logs
announce it worldwide). Never rely on an address being unknown; every site is secure
from second zero or not at all.

**6. Collect the least, keep it the shortest.**
Don't store what you don't need, and delete what you no longer need. The visit counter
uses no cookies and keeps no internet addresses; an enquiry is emailed and not kept,
and is held only while the host can't send it. A client's data that was never stored
can never leak.
