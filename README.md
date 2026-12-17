# Bearttack — Series 11 drop page

A small, free-to-host, single-page shop site for Bearttack. No build step, no frameworks, no paid tools.

Live site: https://cameronorr2011-beep.github.io/bearttack/

## Files

- `index.html` — the whole page (hero, marquee, Series 11 drop, story, shop grid, outro, footer, SEO tags).
- `styles.css` — all styles and animations. System fonts only, so it loads fast.
- `favicon.svg` — small "BT" icon.
- `assets/img/` — the 4 real product photos, downloaded from the Etsy shop image links:
  - `series11-tee.jpg` — Bearttack Series 11 T-shirt
  - `series11-hoodie.jpg` — Bearttack 11 Series Hoodie
  - `original-founded-tee.jpg` — Bearttack Original Founded Tee
  - `common-tee.jpg` — Bearttack Common T-shirt (also used as the share image)
- `.github/workflows/pages.yml` — the free deploy job. On every push to `main` it copies the site files, downloads the 4 photos from Etsy's image links into `assets/img/`, and publishes to GitHub Pages.

To swap a photo later, edit the image URL in `.github/workflows/pages.yml` (or commit a new file at the same path). Keep photos square and under ~200 KB.

## Prices and links

Prices, Etsy links, and the shop URL are inside `index.html`. If a price changes on Etsy, search for the price (for example `25.94`) and update it in the Series 11 drop, the shop grid, and the SEO data block at the top. Commit to `main` and the site updates itself in about a minute (Actions tab shows the deploy).

## Run locally

Open `index.html` in a browser, or run:

```
python3 -m http.server 3000
```

Then open http://localhost:3000. The photos in `assets/img/` are local copies for preview; the live build fetches them from Etsy.

## Hosting (free)

GitHub Pages serves the public repo `cameronorr2011-beep/bearttack` at no cost. No card, no paid domain, no login needed for visitors.

If you ever move to another address, replace `https://cameronorr2011-beep.github.io/bearttack/` in `index.html` (canonical link, share image links, and JSON-LD block).
