# Glossary

One word for each idea, used the same way in conversation, code, documents and the control panel. This page is [[Rule 11|Rule-11-Speak-the-clients-words]] written down.

- **Client word:** what clients see, when it differs.
- **Not:** words we avoid for this idea, so they do not creep back in.
- **In code:** the name in the code, where there is one.

A new term goes here before it is used. If you find two words for one idea, pick one here and change the other.

Sections: [The product](#the-product) · [Content](#content) · [Publishing](#publishing) · [People and signing in](#people-and-signing-in) · [Hosting and tools](#hosting-and-tools) · [Forms](#forms) · [Building the code](#building-the-code)

## The product

### Astro site rules

The rules a client's Astro site follows from its first day, so Slim Killer can be added
after the client approves the website without rework. See [[Astro site rules]].

- **Not:** site contract, site standard, the bible (fine in conversation)

### Client site

One client's website project: their Astro site, theme, modules and content, in their own Git repository. It uses core.

- **Client word:** your website
- **Not:** instance, theme, install

### Control panel

The part of a client site where people sign in and edit: `/cp` on the client's own domain.

- **Client word:** control panel
- **Not:** admin, back end, dashboard (the dashboard is one page of it), CMS
- **In code:** `src/Http/ControlPanel/`, the `/cp` address

### Core

This repository: the control panel, `hammer` and everything every client site shares. Released as tagged versions.

- **Not:** framework, engine, platform

### Dashboard

The first page of the control panel after signing in.

- **Client word:** dashboard

### hammer

The command-line tool: `php hammer <command>`. A hammer, not an artisan.

- **Not:** artisan, CLI (fine as a description, not as its name)
- **In code:** `hammer`, `src/Console/`

### Slim Killer

The product: Astro websites that clients edit in a small PHP control panel, on ordinary shared hosting.

- **Not:** Slim Edge (its old working name)

### Tier

The ways Slim Killer is sold: Edge Static (no control panel) and Edge Blog (control panel). Catalogue mode (products and enquiries, for dealerships, property and tours) is a way of running either, not a tier. Card payments go to Shopify, never Slim Killer.

## Content

### Body

The Markdown text of an entry, below the front matter.

- **Client word:** text
- **Not:** content (too broad)

### Building block

A shape of content that every client site uses the same way: an image, a link, a
section, a quote, a call to action, a gallery, a card, and the page's search details.
`@monatemedia/slim-killer-astro` gives each one's schema; each site's components decide
how it looks. See [[Field names and building blocks]].

- **Client word:** none; clients see the block's own name, for example "Section"
- **Not:** component (that is the code that draws it), widget, module
- **In code:** `image()`, `link()`, `seo()`, `card()`, `quote()`, `cta()`, `section()`, `gallery()`

### Collection

A group of content files of one kind, with one schema: articles, packages, destinations.

- **Client word:** the collection's own name, for example "Articles"
- **Not:** post type, content type, table

### Content

The words and images of a site: Markdown files and images in the client site's repository. Core updates never touch it.

- **Client word:** content

### Editor hint

A note on a schema field, added with Zod's `.meta()`, that tells the control panel how to show it: a label (`title`), help text (`description`) and which editor to use (`input`: text, textarea, markdown or image).

- **Not:** annotation, widget

### Entry

One file in a collection: one article, one package.

- **Client word:** page, or the collection's own word ("article")
- **Not:** post, record, document

### Front matter

The fields at the top of a content file, between the two `---` lines: title, description, images.

- **Client word:** the form's fields; clients never see the words "front matter"
- **Not:** metadata, header, YAML header
- **In code:** `FrontMatter` (spike S4)

### Graphic

An image that is already optimised: a map, flag, logo, diagram or SVG. Kept in
`content/graphics/` and copied into the site exactly as it is, never compressed. See
[[Astro site rules]], rule 3.

- **Not:** icon (unless it is one), asset, illustration

### List page

A page that lists the entries of a collection, such as /articles/. Its own text (heading,
introduction, banner) is in `content/<collection>-list/index.md`.

- **Client word:** the page's name, for example "Articles list"
- **Not:** index page, archive, overview

### Photo

An image the site compresses when it is built. Kept in `content/images/`. The panel takes a new one through **Upload a new photo** (checked, turned the right way up, at most 2400 px, saved as JPEG) and offers the existing ones through **Choose a photo**. Its file name comes from the uploaded file, or from its description when that name says nothing.

- **Client word:** photo, image
- **In code:** `PhotoProcessor`, `StagedPhotos`, `PhotoLibrary`
- **Not:** picture, media, upload

### Preview

A small copy of a photo or graphic (at most 400 px), made by the site's build so the panel can show it. Never shown to visitors.

- **In code:** `_slim-killer/previews/`, `tools/export-previews.mjs`, `/cp/photos/<name>`
- **Not:** thumbnail

### Schema

The definition of a collection's fields, in the client site's `content.config.ts`. The single source of truth for every editing form.

- **Not:** model, blueprint, field definition (in the control panel)

### Web address

The last part of a page's address on the site (`/destinations/iceland/`). It comes from the entry's file or folder name. The panel shows it but does not change it: a new address breaks links, so changing it is the developer's job.

- **Client word:** Web address
- **Not:** URL, permalink, slug (to clients)
- **In code:** `slug`

## Publishing

### Build

GitHub Actions turning the client site into finished web pages (`astro build`), published to the `dist` branch.

- **Client word:** Publishing (the "Building" stage)
- **Not:** compile, generate

### Commit

One recorded change in Git. One save makes one commit, with its text and images together.

- **Client word:** (not shown; clients see Save)

### Conflict

Someone else saved the same page after this person opened it. Nothing is written: the form keeps what she typed, and the panel fetches the newer version, so Discard changes shows it.

- **Client word:** "Someone saved this page after you opened it"
- **Not:** clash, merge conflict, collision
- **In code:** `SaveResult::conflict()`

### dist branch

The branch in a client site's repository that holds only the finished build. The host fetches from it.

- **In code:** `dist`

### Fetch

The host downloading a finished build from GitHub and unpacking it into a new release. Started by the webhook; cron checks for a missed one every few minutes.

- **Client word:** Publishing (the "Going live" stage)
- **Not:** deploy, pull (used for the principle "the host pulls"), sync, download
- **In code:** `hammer deploy:fetch`

### Live

What the public sees now.

- **Client word:** Live
- **Not:** production (to clients), published

### Publish

The client's word for the whole path from Save to Live: build, fetch, switch. The control panel shows the stages Saved, Building, Going live, Live, with a time estimate taken from the site's own recent publishes.

- **Client word:** Publish, Publishing…, Live
- **Not:** deploy (to clients)

### Release

One finished build, unpacked into its own folder on the host. The site shows one release at a time; the previous one is kept for rollback.

- **Client word:** version (in "go back to the previous version")
- **Not:** deployment, snapshot

### Rollback

Switching back to the previous release.

- **Client word:** Go back to the previous version
- **In code:** `hammer deploy:rollback`
- **Not:** revert (that is a Git word for something else)

### Save

What a person does in the control panel. For the system, a save is one commit to the client site's repository.

- **Client word:** Save
- **Not:** submit, update, commit (to clients)

### Switch

Pointing the website at a new release, in one step, by rewriting one `.htaccess` file.

- **Client word:** Live
- **Not:** swap, flip, deploy

### Webhook

A web address one system calls to tell another that something happened. GitHub calls the host's webhook when a new build is ready; the host then fetches the build itself and starts at once. Picture a doorbell: it announces, it never comes in. GitHub never pushes files onto the host.

- **Client word:** (not shown)
- **Not:** doorbell (except as the picture above), callback, ping, hook (on its own)
- **In code:** `/cp/hooks/build-ready` (`BuildReadyAction`)

### Working copy

The host's copy of the client site's content, which the panel reads from. GitHub holds the real version; the panel updates its copy after each save, and after a conflict.

- **Client word:** none; clients never see it
- **Not:** cache, local copy, checkout
- **In code:** `ContentRepository`

## People and signing in

### Administrator

Monate Media: a person who looks after the site, updates and recovery.

- **Client word:** administrator
- **Not:** admin (in text; fine in code), superuser
- **In code:** `Role::Admin`

### Audit log

The record of sign-ins, failed sign-ins, password and two-factor changes, and resets.

- **In code:** `AuditLog`

### Authenticator app

The phone app that shows the six-digit codes. We suggest Google Authenticator; any authenticator app works.

- **Client word:** authenticator app

### Recovery code

One of eight single-use codes shown once when two-factor is set up. Signs in once instead of the six-digit code. Only hashes are stored.

- **Client word:** recovery code
- **Not:** backup code, emergency code
- **In code:** `RecoveryCodes`

### Setup link

A private link to the setup page, printed by `hammer setup:link`. Works for one hour.

- **In code:** `SetupLink`

### Sign in

Proving who you are: email address and password, then a six-digit code.

- **Client word:** Sign in, Sign out
- **Not:** log in, login, log on
- **In code:** `/cp/sign-in`, `/cp/sign-out`, `SignInAction`, `SignInThrottle`

### Site owner

The client: a person who edits their own site.

- **Client word:** site owner
- **In code:** `Role::Owner`

### Two-factor

The second step of signing in: a six-digit code from an authenticator app, or a recovery code. Required for everyone.

- **Client word:** two-factor sign-in, six-digit code
- **Not:** 2FA, MFA, OTP (in text for clients)
- **In code:** `Totp`

### Welcome link

A single-use link, valid for 72 hours, that `hammer install`, `user:create` and `user:reset` print. The person opens it to choose their own password and set up two-factor.

- **Client word:** welcome link
- **Not:** invite, invitation, activation link
- **In code:** `WelcomeLinks`, the `/cp/welcome` address

### Preferences

A person's own choices in the control panel, at `/cp/preferences`. For now: whether they see the website bar.

- **Client word:** preferences
- **Not:** settings (those are the site's, in `.env`), profile, options
- **In code:** `PreferencesAction`, `templates/cp/preferences.twig`

### Website bar

The small button in the bottom-right corner of the website, for people signed in to the control panel: Edit this page, Control panel, Visits, Hide this bar. Visitors never see it, and signed-in browsers aren't counted. See [[Website bar]].

- **Client word:** the website bar, "the button on your website"
- **Not:** admin bar, toolbar, editor bar (in text; `editor-bar.js` in code)
- **In code:** `editor-bar.js`, `editor-bar.css`, `MeAction` (`/cp/me`), `WebsiteBar`, the `slim-killer-editor` marker

## Hosting and tools

### Cron

The host's timer that runs a command every minute. Slim Killer needs one cron line, `hammer cron:run`, which runs each [job](#job) when it is due.

- **Client word:** scheduled task
- **Not:** scheduler, timer

### Job

One thing `hammer cron:run` does on a timer, such as the heartbeat, the contact form's held messages, or the check for a missed build. Each has a name, how often it runs, its own lock and its own record.

- **Client word:** none (clients never see jobs)
- **Not:** task, cron job (that is the line in the host's control panel), queue
- **In code:** `CronJob`, the `cron.jobs` list, `storage/cron/<job>.json`

### Host

The server that serves a client site, usually shared hosting such as Hostinger.

- **Client word:** hosting
- **Not:** server (fine), box, VPS (a different thing)

### Host check

One check that `hammer doctor` runs: PASS, WARN, FAIL or INFO.

- **Not:** health check, test
- **In code:** `PhpCheck`, `HostCheck`, `Status`

### Quality gates

The checks that must pass before a branch is merged: Pint (code style), PHPStan (types) and Pest (tests). The branch scripts run them.

- **Not:** CI checks, linters

### Sandbox

A throwaway copy of a client site used for spikes, so the real site is never touched.

### Spike

A short experiment that answers one question and is then thrown away. Slim Killer's spikes S1 to S5 tested committing from PHP, fetching builds, reading Astro's schemas, editing files without changing them, and timing a save to live.

- **Not:** prototype (a prototype is kept), proof of concept

## Forms

### Batch

Held messages sent together in one email while the circuit breaker is on, every 15 minutes by default.

- **Client word:** "messages now come together in one email"
- **Not:** digest, bundle, queue flush
- **In code:** `Letters::several()`, `batchEvery`

### Circuit breaker

The contact form's guard against a flood of email. Up to 10 emails an hour go out at once; past that it turns on, tells the business once, and sends held messages in batches until a quiet spell turns it off. It keeps the host from blocking the account for sending too much.

- **Client word:** "your contact form is busy"
- **Not:** throttle, rate limit (that is the limit per visitor), cap
- **In code:** `Outbox`, `breaker.txt`, `sendAtOnce`

### Contact form helper

The one PHP file (`contact.php`) that a site's contact form posts to. It checks the form, stops spam and emails the message. It lives in the `slim-killer-forms` repository and is copied into each site.

- **Client word:** contact form
- **Not:** form handler, mailer, contact script
- **In code:** `ContactHandler`; the repository `monatemedia/slim-killer-forms`

### Held message

A message waiting to be sent: the circuit breaker is on, or the host couldn't send. Kept outside the website, readable by the account only, and deleted the moment it is sent.

- **Not:** queued, stored, saved (a held message is never kept for its own sake)
- **In code:** `Delivery::Held`, the `held/` folder

### Send what is due

The command that sends a batch whose time has come, or a held message the host can now send: `php contact.php send-due`. On Slim Killer, `hammer cron:run` does it every minute; elsewhere a cron line runs it. Posting the form also does it.

- **Not:** flush, process the queue
- **In code:** `Outbox::sendDue()`

## Visit counter

### Visit counter

Slim Killer's own count of what visitors do on a website: pages opened, buttons tapped, forms sent, and where each visit came from. It uses no cookies and no other company. See [[Visit counter]].

- **Client word:** visits, "site statistics" (the switch in the privacy settings)
- **Not:** analytics (that is Google Analytics), tracking, pixel, page views table
- **In code:** `SlimKiller\Visits`, `VisitCounter`, `visits.js`, `cp/visit.php`

### Event

One thing the visit counter counted: a page opened, a button tapped, or a form sent.

- **Not:** hit, page view (a page view is one kind of event), action
- **In code:** `Event`, `EventKind` (`page`, `tap`, `form`), the `visit_events` table

### Visitor code

The short code that ties one visitor's events together for one day. Made from the internet address, the browser and the site, with a secret that is deleted when the day ends. Nobody can be followed from one day to the next, and the internet address is never kept.

- **Not:** visitor ID, fingerprint, cookie, session
- **In code:** `VisitorCodes`, the `visitor_secrets` table

### Source

Where a visit came from: a campaign's tags (`utm_source`), a Google Ads click, the website that sent the visitor (Google search, Facebook, another site), or "direct". Every event in a visit takes the source of the visit's first event.

- **Not:** channel, referrer (the referrer is one way to find the source)
- **In code:** `source`, `medium`, `campaign`

### Daily totals

Each finished day added up: how many visitors and events, by page, button, form, source and device. Always kept for good, even on a site that deletes its single events after a time (`VISIT_EVENTS_MONTHS`).

- **Not:** rollup, aggregates (in the domain sense), summary table
- **In code:** `VisitLog::addUpBefore()`, the `visit_days` table


### Visits page

The page in the control panel that shows what the visit counter counted: `/cp/visits`, from the "Visits" tile on the dashboard.

- **Client word:** Visits
- **Not:** analytics, stats dashboard, reports
- **In code:** `VisitsAction`, `templates/cp/visits.twig`

### Visit report

The email that arrives every morning with yesterday's visits next to the 7-day average.

- **Not:** digest, analytics email, stats
- **In code:** `VisitReport`, `VisitReportJob`, `VISIT_REPORT_TO`

### Email layout

The one look every email from Slim Killer shares: `templates/mail/layout.html.twig` and its plain-text twin. A new email fills in its "content" and "why" blocks.

- **Not:** email template (that is one email's own file), theme
- **In code:** `LetterWriter`, `Letter`, `Mailer`

## Building the code

### Aggregate

Objects that must be correct together at the same instant, changed as one. See [[Rule 10|Rule-10-Small-aggregates]].

### Binding

A line in the container's definitions that says which implementation to use for an interface. A client site changes behaviour by changing a binding.

- **Not:** registration, provider

### Ceremony

The extra structure domain modelling adds: value objects, aggregates, exception trees. Worth it only where the rules are hard. See [[Rule 7|Rule-7-Ceremony-must-be-paid-for]].

### Container

The object that builds every other object and hands each one what it needs (PHP-DI).

- **Not:** service locator (the misuse to avoid), DI framework

### Domain

The part of the code that holds business rules. In Slim Killer, mostly the publish pipeline and sign-in. See [[Rule 7|Rule-7-Ceremony-must-be-paid-for]].

- **Not:** business logic layer, model layer

### Entry point

Where a program starts and everything is wired together: `hammer` and the control panel's `public/cp/index.php`. See [[Rule 1|Rule-1-Config-at-the-entry-point]].

- **Not:** bootstrap (that is the folder), main

### Fake

A stand-in for the outside world in tests, such as a fake clock or a fake GitHub.

- **Not:** mock (a mock checks calls, which [[Rule 2|Rule-2-Test-behaviours-not-layouts]] avoids), stub

### Invariant

A rule that must always be true, such as "a release cannot go live before it is checked".

- **Not:** constraint, validation (validation is how you check one)

### Value object

A small read-only object that is valid from the moment it exists, such as `EmailAddress`. See [[Rule 9|Rule-9-Illegal-states-unrepresentable]].
