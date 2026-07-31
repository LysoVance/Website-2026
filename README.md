# LysoVance Therapeutics — landing page

Static single-page site. No build step, no dependencies to install, no server-side code.

## ⚠️ Before you publish: remove the noindex tag

`index.html` currently contains this line (near the top, around line 8):

```html
<meta name="robots" content="noindex, nofollow">
```

That tag tells Google and other search engines **not** to index the page. It was
added for private review copies. **Delete that one line before this becomes the
live public site**, or lysovance.com will not appear in search results.

Leave it in place if you're only sharing a private preview link.

## What's in this folder

```
index.html      The entire page — all CSS and JavaScript are inline.
favicon.svg     Browser tab icon.
fonts/          The three typefaces, self-hosted (9 .woff2 files).
README.md       This file.
```

Fonts are bundled rather than loaded from Google Fonts, so the page renders
correctly offline, on a locked-down corporate network, and with no third-party
requests. Only the `latin` character set and the weights actually used are
included, to keep the folder small (~172 KB of fonts).

## Viewing it locally

Double-click `index.html`. It opens in your browser and works fully offline.

## Deploying

**Netlify Drop** (fastest, free)
1. Go to https://app.netlify.com/drop
2. Drag this **entire folder** onto the page — not just `index.html`, or the
   fonts and favicon won't be found.
3. You get a live URL immediately. You can attach lysovance.com to it later in
   the Netlify dashboard under Domain settings.

**Any other static host** (Cloudflare Pages, GitHub Pages, S3, Vercel, or a
traditional web host over FTP): upload the *contents* of this folder to the web
root. `index.html` must sit at the top level so it loads as the default page,
with the `fonts/` folder beside it.

**Squarespace**: this is a standalone HTML page and can't be dropped into a
Squarespace template as-is. To use it, you'd point the domain at one of the
hosts above instead.

## Editing

Everything lives in `index.html`. Search for these markers:

| To change | Look for |
|---|---|
| Colors | the `:root` block at the top (CSS custom properties) |
| Contact address | `info@lysovance.com` |
| Team bios | `<!-- LEADERSHIP -->` |
| Nav links | `<div class="navlinks">` |
| Page title / description | the `<title>` and `<meta name="description">` tags |

Keep the file paths intact — `fonts/…` is referenced from inside the `@font-face`
rules in `index.html`.

## Notes

- Responsive; tested from 320 px through desktop widths.
- The pipeline section was intentionally removed and is preserved in a separate
  backup file (`lysovance-FULL-with-pipeline.html`) if you want it restored.
- The nav "Partner with us" button wraps to two lines at 320 px (old iPhone SE).
  Cosmetic only, and it affects no current mainstream phone.
