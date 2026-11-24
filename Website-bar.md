# Website bar

While someone is signed in to the control panel, a small button sits in the
bottom-right corner of their website: just above the site's own floating button, if it
has one marked `data-website-bar-above` (like a round WhatsApp button). Tapped, it opens
to:

- **Edit this page**: straight to the page's form in the control panel. Pages that
  aren't edited in the panel say so instead.
- **Control panel** and **Visits**.
- **Hide this bar**: gone from this browser until the person next opens the control
  panel's dashboard.

Hold the button and drag it anywhere on the screen to get it out of the way. It stays
where it was put in that browser (`slim-killer-bar-place`), and the menu opens towards
the middle of the screen, wherever the button is. **Flick it** off the screen to hide
it, the same as "Hide this bar"; it comes back where it was.

Visitors never see it and never download it.

## Not counted while signed in

A browser signed in to the control panel is never counted by the [[Visit counter]],
whether the bar shows or not. On the Visits page, **Don't count this browser** leaves a
browser out even when nobody is signed in (a phone used to check the website, say).

## Preferences

Each person chooses on **Preferences** (linked from the dashboard's "Your account"):

- **Show it** (the default). It can still be hidden from the bar itself, until the
  dashboard is next opened.
- **Don't show it.** The website looks exactly as visitors see it. Still not counted.

A change shows at once in the browser it was made in, and on other devices once the
control panel is opened there.

## How it works

The website's pages are plain files: no server code runs behind them, so a page can't
ask who is signed in (rule 13, [[Slim Killer rules]]). The control panel's session cookie
is also hidden from JavaScript, and only sent to `/cp`. So:

1. The dashboard and Preferences leave a marker in the browser's storage,
   `slim-killer-editor` (`{"bar": "show", "closed": false}`). The sign-in page takes it
   away again.
2. `visits.js`, which every page already loads, reads it. With a marker it counts
   nothing, and unless the bar is hidden it loads `/cp/assets/editor-bar.js`.
3. The bar doesn't trust the marker. It asks `/cp/me?path=/this/page/`, with the
   panel's own cookie. Signed out (or the session ended): the marker goes, nothing
   shows, and the browser is counted again. Signed in: the answer gives the person's
   name and where to edit this page, worked out from the build's `addresses.json`.
4. The bar draws itself in a shadow root with its own stylesheet, so the website's
   styles can't reach it and it can't reach theirs. No inline styles or scripts.

A faked marker gets someone a button whose links all lead to the sign-in page.
`/cp/me` changes nothing and says nothing about anyone else.

Because the bar comes with `visits.js`, a site needs the visit counter's script on its
pages to get the bar (see [[Visit counter]], "Switching it on for a site").

## Trying it on your own computer

On Herd, `https://slim-killer.test` shows Slim Killer's cover page, not a website, so
"Web address" links land there and no bar appears. To make it behave like a client's
host, with the website at the root and the panel at `/cp`:

1. In `.env`, set `APP_ENV="local"`, with `APP_URL` ending in `.test` and `CONTENT_DIR`
   pointing at a site whose pages load `visits.js`.
2. Build that site, with its panel files (`npm run build:panel`, or `npm run build`
   followed by `node tools/export-addresses.mjs` and `node tools/export-previews.mjs`
   from the site's repository).
3. Open the dashboard once, then the website.

The cover page comes back with any other `APP_ENV`. On staging, the bar's menu says
"Staging: a test copy, hidden from search engines."

## Privacy

The marker and "Don't count this browser" are kept only in the browser of the person
who signed in or asked for them, and are never sent anywhere. They aren't cookies and
don't track visitors, so they need no cookie banner.

| Kept in the browser | When | Removed |
|---|---|---|
| `slim-killer-editor` | Opening the dashboard or Preferences, signed in | On the sign-in page, or when `/cp/me` says the session ended |
| `slim-killer-dont-count` | "Don't count this browser" on Visits | "Count this browser again" |
| `slim-killer-bar-place` | Dragging the button | Never; only where the button sits |
