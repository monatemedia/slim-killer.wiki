# Search Console and Bing

Telling Google and Bing about a client's website, and watching how they read it. Both
are free. Done in two parts: set up before launch ([[Starting a client project]],
step 5), then the sitemap and the first pages on launch day (step 6).

**One account for everything:** sign in to both as the **client's Gmail**, the account
they opened at the start of the project. Bing lets you sign in with a Google account,
so don't make a Microsoft account for the client: it would be one more password for
them to lose.

Google changes its screens from time to time. If a button below has moved, its help
pages have the current one (links at the end).

## Before launch: Google Search Console

1. Open [Search Console](https://search.google.com/search-console), signed in as the
   client's Gmail.
2. **+ Add property**, then **Domain**, and type the bare domain: `example.com`. No
   `www`, no `https://`. A Domain property covers every version of the address, with
   or without `www`, and every page.
3. Google shows a **TXT record**. Add it in the domain's DNS (where the domain's DNS is
   kept, usually the host's control panel), then press **Verify**. DNS can take a while:
   **Verify later** saves it, and you come back to press Verify. Leave the TXT record in
   place for good: removing it unverifies the property.
4. **Settings, Users and permissions, Add user**: add your own Google account with
   **Full** permission, so you can look after the site without the client's password.
   The client stays the owner.

## Before launch: Bing Webmaster Tools

Bing's index also feeds Microsoft Copilot and DuckDuckGo, so it is worth the five
minutes.

1. Open [Bing Webmaster Tools](https://www.bing.com/webmasters) and **sign in with
   Google**, as the client's Gmail. Not a new Microsoft account.
2. Choose **Import** from Google Search Console, sign in as the same Gmail, press
   **Allow**, tick the site and press **Import**. The site arrives verified, with any
   sitemap Search Console has. Bing checks with Search Console from time to time, so
   it stays verified as long as the Search Console property does.

## On launch day

After the site is live on its real address (step 6):

1. **Search Console, Sitemaps:** type `sitemap-index.xml` and press **Submit**. Within a
   day or so its status should say **Success**, with the number of pages it found.
2. **Search Console, URL Inspection:** type the home page's address, press **Test live
   URL**, and when it says the page can be indexed, **Request indexing**. Do the same
   for the two or three pages that matter most (the services, the contact page). There
   is a daily limit on these requests; the sitemap takes care of the rest.
3. **Bing, Sitemaps:** if the sitemap didn't come over with the import, **Submit
   sitemap** with the full address, `https://example.com/sitemap-index.xml`.

## The first weeks

- **Search Console, Indexing, Pages** lists the pages Google found and why some aren't
  indexed. After a move from WordPress, **Not found (404)** shows old addresses Google
  still knows. Give each one a redirect in the site's `slim-killer.json`, the same as
  the ones Visits lists under **Pages not found**.
- **Performance** shows the searches people found the site with. It is the first thing
  to look at when the client asks "is anyone finding us?"

## When the domain changes too

When the new website is on a new domain (the old site was `oldname.co.za`, the new one
`newname.co.za`), Google needs telling once, with the **Change of Address** tool:

1. Verify **both** domains as Domain properties, as the **same** owner (the client's
   Gmail).
2. Send every old address to its new page with a 301: the old domain's host keeps
   redirecting. Keep the redirects for at least 180 days, ideally for good.
3. In the **old** domain's property, open **Settings, Change of address**, choose the new
   property, and follow the checks it runs.

Not for moving to `https`, adding or dropping `www`, or changing host on the same domain:
those need nothing more than the redirects Slim Killer already makes.

## Google's and Bing's own help

- [Add a website property](https://support.google.com/webmasters/answer/34592)
- [URL Inspection tool](https://support.google.com/webmasters/answer/9012289)
- [Change of Address tool](https://support.google.com/webmasters/answer/9370220)
- [Importing sites from Search Console into Bing](https://blogs.bing.com/webmaster/september-2019/Import-sites-from-Search-Console-to-Bing-Webmaster-Tools)
