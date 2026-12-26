# apps.vibkings.com

The public site for Vibkings apps: one page per app, each with its own privacy policy, terms and
support contact. Google Play will not publish an app without a privacy policy at a public URL that
loads for anyone, and this is where it lives.

```
/                          all apps
/style.css                 one stylesheet for every page
/favicon.svg, favicon.png, apple-touch-icon.png   the V mark in the browser tab and on home screens
/CNAME                     apps.vibkings.com — what GitHub Pages serves it as
/afterdark/                After Dark: Street War
/afterdark/privacy.html    ← this URL goes in Play Console
/afterdark/terms.html
/citylife/                 City Life
/citylife/privacy.html     ← this URL goes in Play Console
/citylife/terms.html
/smilerpuzzle/             Smiler: The Legacy Puzzle
/smilerpuzzle/privacy.html ← this URL goes in Play Console, and the game's Settings open it
/smilerpuzzle/terms.html
/suite/                    Vibkings Suite (business app, live at vibkings.com)
/hub/                      Vibkings Business Hub (live at hub.vibkings.com)
/docs/                     Vibkings Docs (pay-per-document app; a BUILD, see below)
/social/                   Vibkings Social Manager (live at social.vibkings.com; own policies there)
/familyshield/             Vibkings Family Shield (parental control; parent app + child app)
/familyshield/privacy.html ← this URL goes in Play Console (both apps)
/familyshield/terms.html
/<app>/cover.*, icon.*      the card and page art (a wide cover, a square icon; jpg, png, webp or svg)
```

**The business apps are different.** Vibkings Suite and the Business Hub are web apps that already
run on their own domains, and one shared set of policies covers both, at
`https://vibkings.com/privacy` and `https://vibkings.com/terms`. So `/suite/` and `/hub/` have only
an `index.html` that links out to those, rather than their own copies: two copies of a privacy
policy drift apart, and the one at vibkings.com is the one users accept in the app. **Vibkings Social Manager** (`/social/`) is the same kind of
link-out page, but it has its **own** policies at `https://social.vibkings.com/privacy` and
`https://social.vibkings.com/terms` (Meta, Google and TikTok review them there), so it links to
those instead. Their cards on
the home page carry a green **Live** badge (`.badge-live`) instead of "Coming soon".

**`/docs/` is different again.** It is the Vibkings Docs web app itself, built from the
vibkings-suite repository (`npm run build:public-docs`, notes in that repo's
`docs/vibkings-docs.md`). Don't edit files in it by hand: to update it, replace the whole folder's
contents with the new `dist-public-docs` contents. Its `cover.svg` and `icon.svg` come with every
build, so the home page card keeps its pictures. Policies are the shared ones at vibkings.com.

**One folder per app.** The next app gets `/thatapp/` with the same three pages, a cover and an
icon image, and a card in the home page's grid. Folders rather than
`afterdark-privacy.html` so nothing collides as the list grows, a new page can be added to one app
without renaming anything, and every page shares one stylesheet.

No frameworks, no fonts, no external requests. The pages work on a phone, follow the system's light
or dark theme, and load instantly on a slow connection — which matters, because a reviewer on a bad
connection who cannot load your privacy policy treats it as missing.

## Publishing it

1. Create a **new, public** GitHub repository — `vibkings-apps` is a reasonable name. Keep it separate
   from any app's source repository: this is a public website, the source is not.
2. Upload everything in this folder, keeping the structure. `CNAME` must be at the root.
3. **Settings ▸ Pages ▸ Source: Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. GitHub reads `CNAME` and sets the custom domain to `apps.vibkings.com` by itself.
5. At whoever runs DNS for `vibkings.com`, add a **CNAME record**: name `apps`, value
   `vibkings.github.io` (no `https://`, no trailing dot needed in most panels).
6. Wait — usually minutes, sometimes an hour. Then in **Settings ▸ Pages**, tick **Enforce HTTPS**
   once the certificate has been issued. It cannot be ticked before that.
7. Open `https://apps.vibkings.com/afterdark/privacy.html` on a phone, in a browser with no account
   signed in, and confirm it loads.

Step 7 is the one that matters. A URL that only works for you is the same as no URL.

## Google Search

- `robots.txt` lets every search engine in and points it at `sitemap.xml`.
- `sitemap.xml` lists every page. **When an app gets a new folder, add its pages there**, and bump a
  page's `<lastmod>` when its content changes.
- Every page has a `<link rel="canonical">` with its one official URL, and the main pages have
  Open Graph tags (the preview card when a link is shared on WhatsApp, X, Facebook…).
- The home page and the Suite and Hub pages carry schema.org JSON-LD (Organization, WebApplication),
  which is what Google reads to understand what each app is.

The site is registered in **Google Search Console**; that is where to see whether pages are indexed
and to resubmit the sitemap after a big change.

## Then in Play Console

- **Policy ▸ App content ▸ Privacy policy** → `https://apps.vibkings.com/afterdark/privacy.html`
  (City Life: `https://apps.vibkings.com/citylife/privacy.html`)
- **Data deletion** → the same URL; section 7 of the policy carries the instructions.
- **Store listing ▸ Website** → `https://apps.vibkings.com/afterdark/`
- **Support email** → the address on the page.

## Keeping it honest

The documents also exist as Markdown in `../legal/`, which is easier to read and diff. Neither copy is
generated from the other, so **change both in the same commit, and change the "Last updated" date in
both.** A privacy policy that no longer matches what the app does is worse than none: it is a promise
to players and to Google that is then broken.

Update the pages when: an SDK is added or swapped, the app starts collecting something new, in-app
purchases go live, or the app reaches a country whose law adds a requirement.

## Once the game is on Google Play

Replace "Coming soon to Google Play" in `afterdark/index.html` with the store link:

```
https://play.google.com/store/apps/details?id=com.vibkingsglobal.afterdarkstreetwar
```

Do not put that link up before the listing is live — a broken store link on the page a reviewer
checks is an avoidable bad impression.

## The domain has to keep working

Once `apps.vibkings.com/afterdark/privacy.html` is filed with Google, it must stay reachable. If the
domain lapses or the subdomain is repointed, the policy 404s and the app can be suspended for it. Keep
`vibkings.com` on auto-renew, and do not reuse the `apps` subdomain for anything else.
