# Google reviews section

How to put a business's Google reviews on its Slim Killer website: the rating, a row of
review cards that slide by themselves, and buttons to see every review on Google or leave
one. Search engines, AI assistants and the [[Astro site rules]] checklist all look for
reviews on a site; most small businesses have good ones on Google and none on their
website.

It was first built for monatemedia.com, then improved on a client site (whole cards, the
site's own button corners, long reviews cut short). This page is the improved version.
Until the components move into `@monatemedia/slim-killer-astro` with the rest of the
Astro template, copy them from the most recent site that has the section.

## What it looks like

- **Wide screen:** two columns. On the left the heading, then the rating (**5.0** and
  five stars), "From 26 reviews on Google", and two buttons, one under the other, as wide
  as the column. On the right the review cards, two whole cards at a time, sliding along
  by themselves, with dots underneath.
- **Phone and tablet** (one column): the heading, rating and count centred; the two
  buttons side by side; then one whole card at a time.

Never part of a card: a card is either all in view or not at all. See [Cards](#cards).

## Content

All of it is content the client can change in the control panel (Astro site rule 5).

In the **settings** (`content/settings/index.md`):

```yaml
google:
  rating: "5.0"          # as Google shows it
  reviewCount: 26
  profile: "https://maps.google.com/?cid=<number>"   # the listing, for "See all reviews"
  logo:
    src: "google-g.png"  # Google's multicoloured G, in content/graphics
    alt: ""
social:
  google: "https://g.page/r/…/review"   # "write a review", for "Leave a review"
```

On the **home page** (`content/home/index.md`):

```yaml
reviews:
  heading: "What Our Customers Say"
  items:
    - name: "Reviewer's name, as Google shows it"
      stars: 5
      date: "October 2026"
      href: "https://maps.app.goo.gl/…"   # this review on Google
      text: "The review, word for word.\n\nLine breaks as written."
  allLabel: "See all reviews"
  leaveLabel: "Leave a review"
```

In the schema (`site/src/content.config.ts`): `google` is optional in the settings, and
`reviews` optional on the page, so a site without reviews builds without the section. The
review list's help text in the panel says: **Copied word for word from Google. Only real
reviews.**

## Components

| File | What it does |
|---|---|
| `Stars.astro` | A row of stars out of five, read out as "5 out of 5 stars" (a `visually-hidden` span; add that class to the site's CSS if it hasn't one). `silent` leaves the words out when the number beside it already says the rating. |
| `ReviewCard.astro` | One review, laid out as Google shows it: a coloured circle with the first letter (Google's colours, picked from the name) or the reviewer's own picture, the name, the date, the stars, the review. The circle and name link to the review on Google. |
| `GoogleScore.astro` | The left column under the heading: the rating, the count, and the two buttons. |
| `Slider.astro` | Cards that slide from right to left by themselves, with dots. It stops while a pointer or finger is on it, and never moves by itself for anyone whose device is set to reduce motion. Without JavaScript it's a row you swipe. |
| `Link.astro` | A link to another website opens in a new tab, so the visitor keeps the site open behind it. |

The page puts the heading and `GoogleScore` in the left column and the `Slider` of
`ReviewCard`s in the right, in a two-column grid that becomes one column at the site's
tablet width.

## Getting the links

**The listing link** ("See all reviews"). The client's "write a review" link,
`https://g.page/r/<code>/review`, carries the listing's number. Decode it:

```bash
python3 -c "import base64,struct,sys; s=sys.argv[1]; b=base64.urlsafe_b64decode(s+'='*(-len(s)%4)); print('https://maps.google.com/?cid=%d' % struct.unpack('<Q', b[1:9])[0])" <code>
```

Open the result once to check it shows the business. Or, on Google Maps, open the
listing and tap **Share**.

**Each review's link.** On Google Maps, open the review and tap **Share**: a
`maps.app.goo.gl/…` link. Check no two reviews were given the same link (it's easy to copy
one twice).

## Choosing and copying reviews

- **Only real reviews, word for word.** Fix nothing, not even a typo. Keep the reviewer's
  line breaks; leave out a row of star emoji at the end (the card draws the stars).
- **Names as Google shows them.** A business that reviewed under an account name like
  "Orders | Business Name" can show as the business name.
- **Never the builder's own review** of the client, or a relative's.
- **Pick for what they say:** about eight, covering the main services and the selling
  points customers mention in their own words. Freshest and strongest first. One in
  another language suits a business whose customers speak it.
- **Dates:** Google shows "2 months ago", which goes stale. Write the month it works out
  to ("October 2026"); for "a year ago", the year.
- **Ask the client** before they go live. Their reviews are public, but it's their site.

## Cards

- **Whole cards only.** One card per view below 64em, two above
  (`flex-basis: calc(50% - 0.5rem)` with a `1rem` gap), with `scroll-snap-align: start`
  and `scroll-snap-stop: always`. The first version showed 88% of a card so the next one
  peeked in as a hint to swipe; a peeking card looks like a mistake, and the dots already
  say there's more.
- **Long reviews are cut.** A review over about 420 characters, or with more than three
  line breaks, shows its first nine lines ending in "…" (`-webkit-line-clamp: 9`), with
  **Read more on Google** at the foot of the card, to that review. The cards in a row are
  as tall as the tallest, so one very long review would stretch them all.
- **Colours:** Google's yellow for the stars (`#fbbc04`) and Google's colours for the
  letter circles; the card itself in the site's palette.

## Buttons

- **See all reviews** in Google's blue (`#1a73e8`) with Google's G on a white circle
  (Google asks for the G on white), so it reads as Google's.
- **Leave a review** outlined in the site's main colour, filling on hover, so the Google
  button stays the first thing to tap.
- **The site's own button corners,** not pills, so they match the site's other buttons.
- **Full width of the left column** on a wide screen, one under the other. **Side by
  side** on a phone, centred: keep the labels short ("See all reviews", not "See all
  reviews on Google") so both fit on a 375-pixel-wide phone.
- **The rating number in bold** in a weight the site actually loads. A site that loads
  only one weight of its text font shows no bold: use the heading font.

## Business details for search engines

Add these with the reviews, on every page: a `LocalBusiness` block (JSON-LD, built from
content in `src/schema.ts` and written by the layout) with the name, phone, email, logo,
image, the areas served and the `google.profile` and social pages in `sameAs`. Opening
hours come from their own field, **Hours for search engines** (days, opens, closes),
because a free-text hours line like "Sunday bookings on request" can't be read by a
search engine. Leave out a star rating (`aggregateRating`): Google doesn't show a
business's own ratings of itself.

## Before handover

- Look at it on an older iPhone and a wide screen: whole cards only, the buttons side by
  side on the phone, no review cut mid-word without its link.
- Tap every review's name, **Read more on Google**, **See all reviews** and **Leave a
  review**: each opens the right page on Google in a new tab.
- Run our website check: "Customer reviews on the site" and "Business details for search
  engines" both pass.
