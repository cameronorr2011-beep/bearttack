# Bearttack — Series 11 drop page

A small, free-to-host, single-page shop site for Bearttack. No build step, no frameworks, no paid tools.

Live site: https://cameronorr2011-beep.github.io/bearttack/

## Files

- `index.html` — the whole page (hero, marquee, Series 11 drop, story, shop grid, outro, footer, SEO tags).
- `styles.css` — all styles and animations. System fonts only, so it loads fast.
- `favicon.svg` — small "BT" icon.
- `assets/img/` — the 4 real product photos (from the Etsy shop RSS feed):
  - `series11-tee.jpg` — Bearttack Series 11 T-shirt
  - `series11-hoodie.jpg` — Bearttack 11 Series Hoodie
  - `original-founded-tee.jpg` — Bearttack Original Founded Tee
  - `common-tee.jpg` — Bearttack Common T-shirt (also used as the share image)

To swap a photo later, replace the file with the same name. Keep it square and under ~200 KB.

## Prices and links

Prices, Etsy links, and the shop URL are inside `index.html`. If a price changes on Etsy, search for the price (for example `25.94`) and update it in the Series 11 drop, the shop grid, and the SEO data block at the top.

## Run locally

Open `index.html` in a browser, or run:

```
python3 -m http.server 3000
```

Then open http://localhost:3000

## How it is hosted (free)

The site is published with GitHub Pages from the public repo `cameronorr2011-beep/bearttack`, branch `main`, root folder. GitHub rebuilds the page automatically after every change to `main`.

To update the live site: edit the files here, then commit and push to `main` (or upload the changed files in the GitHub web editor).

The old Cloudflare Pages option still works too (Workers & Pages → Create → Pages → Upload assets, drag this folder in). If you switch to another address, replace `https://cameronorr2011-beep.github.io/bearttack/` in `index.html` (canonical link, share image links, and JSON-LD block).
