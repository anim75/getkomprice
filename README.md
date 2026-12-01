# getkomprice — price compare (Bangladesh)

Single-page site (`index.html`, no build step) that compares gadget, appliance and motorcycle prices across Bangladeshi shops.

## Buying guides (articles)
- Data lives in the `ARTICLES` array inside `index.html` (title, short description, category, body, related product ids).
- Each article has its own photo, loaded by **direct URL** from Pexels (free licence) — nothing is downloaded or re-uploaded.
- Image fallback chain: main Pexels photo → a second, topic-matched Pexels photo → a branded placeholder drawn in SVG. No photo is reused across articles.
- Cards use a fixed 16:9 frame with `object-fit: cover`, so every image has the same size and ratio on desktop, tablet and mobile.
- Routes: `#guides` (all guides), `#a-<article-id>` (one guide). The 4 newest guides also show on the home page.

## Hosting
Any static host works (Vercel, Netlify, GitHub Pages). External photos are blocked inside Claude artifact previews, so open it from a normal host to see them.
