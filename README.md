# Bearttack — shop page

A small, free-to-host, single-page shop site for Bearttack. No build step, no frameworks, no paid tools.

Live site: https://cameronorr2011-beep.github.io/bearttack/
First version (kept as it was): https://cameronorr2011-beep.github.io/bearttack/old/

## Files

- `index.html` — the main page: hero, Series 11 drop, story, shop grid, closing block, footer with the verse.
- `styles.css` — all styles and the one load animation. Archivo comes from Google Fonts (free); body serif is the system Georgia.
- `favicon.svg` — small "BT" icon.
- `old/` — the first version of the site. Do not edit it; it lives at `/old/`.
- `assets/img/` — the 4 real product photos, downloaded from the Etsy shop image links.
- `.github/workflows/pages.yml` — the free deploy job. On every push to `main` it copies the site files, downloads the 4 photos from Etsy's image links, copies the photos into `old/assets/img/`, and publishes to GitHub Pages.

## Change the verse

Open `index.html` and find `<!-- VERSE START` in the footer. Change the text inside `<blockquote>` and the reference inside `<figcaption>`. Edit nothing else. Commit to `main` and the site updates in about a minute.

Current verse: “I can do all things through Christ which strengtheneth me.” Philippians 4:13, King James Version.

## Prices and links

Prices, Etsy links, and the shop URL are inside `index.html`. If a price changes on Etsy, search for the price (for example `25.94`) and update it in the Series 11 drop, the shop grid, and the SEO data block at the top. To swap a photo, edit the image URL in `.github/workflows/pages.yml`.

## Run locally

Open `index.html` in a browser, or run:

```
python3 -m http.server 3000
```

Then open http://localhost:3000. The photos in `assets/img/` are local copies for preview; the live build fetches them from Etsy.

## Hosting (free)

GitHub Pages serves the public repo `cameronorr2011-beep/bearttack` at no cost. No card, no paid domain, no login needed for visitors.
