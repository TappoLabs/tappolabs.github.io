# tappolabs.github.io

Studio site for **TappoLabs** — a single static page listing the three Android apps.

Live at <https://tappolabs.com/> (and `www`). The repo name is historical: GitHub Pages was the
first host and still answers on <https://tappolabs.github.io/>, but the domain is served by
Cloudflare Pages now. See **Deploying**.

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | Studio page. No build step, no dependencies beyond Google Fonts. |
| `tappo/index.html` | Tappo landing page (SoftwareApplication, Organization, BreadcrumbList JSON-LD). |
| `tappo/features/index.html` | Tappo features page, one section per feature with Free/Pro availability. |
| `tappo/faq/index.html` | Tappo FAQ (FAQPage + BreadcrumbList JSON-LD; every answer visible in the HTML). |
| `tappo/tappo.css` | Styles shared by the three Tappo pages. |
| `robots.txt`, `sitemap.xml` | Crawl rules and sitemap. Add new pages to the sitemap. |
| `favicon.svg` | Studio mark — three dots, one per app. |
| `assets/*.png` | App launcher icons (Tappo, adrift, Watercolor Sort). |
| `app-ads.txt` | AdMob authorised-sellers file. Must stay at the domain root. |

## Apps

| App | Play listing | Package |
| --- | --- | --- |
| Tappo | [Auto Tapper - Tappo](https://play.google.com/store/apps/details?id=com.tappo.autotapper) | `com.tappo.autotapper` |
| adrift | [adrift - cognitive shuffle](https://play.google.com/store/apps/details?id=com.tappolabs.adrift) | `com.tappolabs.adrift` |
| Watercolor Sort | [Watercolor Sort: Paint Puzzle](https://play.google.com/store/apps/details?id=com.tappo.watersort) | `com.tappo.watersort` |

Privacy policies live in their own repos (`tappo-privacy`, `adrift-privacy`, `watersort-privacy`) and are linked from the footer.

## Deploying

**The live domain is Cloudflare Pages, and it is a direct upload — a push to `main` does NOT
reach it.** The project is `tappolabs` on the Cloudflare account that also holds the
`tappolabs.com` zone and the `watersort-gift` Worker.

```bash
cd /path/to/TappoLabs
npx wrangler pages deploy .      # publishes to tappolabs.com
git push                          # separately, keeps the repo and tappolabs.github.io in step
```

Connecting the GitHub repo to the Pages project in the dashboard would collapse those two into
one push; it is not connected today.

`tappolabs.com` and `www.tappolabs.com` are custom domains on that project. DNS lives in
Cloudflare: both are `CNAME -> tappolabs.pages.dev`, **proxied**. The orange cloud is load-bearing
and not a preference — `watersort-gift` holds path-scoped Worker routes on this same domain
(`/ws/*`, `/.well-known/assetlinks.json`, `/app-ads.txt`), and a Worker route only fires on a
proxied record. Grey-cloud either record and gift links, Android App Links and AdMob's
authorized-sellers check all break at once, while the site itself keeps looking fine.

Worker routes are matched before Pages, so those three paths never reach this site even though
`app-ads.txt` also sits in it. Two copies of one line, deliberately: whichever layer is up
answers.

## Design notes

Paper/ink foundation (`#FBF7EF` on `#1B1A17`), 2.5px keylines with hard offset shadows, Fredoka for headings and DM Sans for body — the same visual language as the Tappo landing page. Each app card carries its own accent colour so the three read as distinct products inside a consistent studio frame.

`app-ads.txt` is required by AdMob for the domain listed as the developer website on Play. Do not
delete it. A 404 there does not look like a broken page — programmatic buyers read a missing
app-ads.txt as unauthorized inventory and stop bidding, so ads keep serving and revenue falls with
nothing wrong in any app. It is served twice on this domain, from here and from the
`watersort-gift` Worker, and the Worker's copy is the one that answers.
