# Cyclone Cycles website

One-page static site for Cyclone Cycles, 4215 Bellaire Blvd, Houston TX 77025 · (713) 668-2104.
Live (test host): https://rad-marshmallow-4be29c.netlify.app

## Files

```
index.html   the whole site (HTML + CSS + JSON-LD + GA4 click events)
img/         photos as .webp (NAME.webp full size, NAME-800.webp for cards) and logo.webp/png
```

Photos and review quotes come from the shop's Google Maps listing (pulled 2026-12-06).
The raw scrape (all reviews, every photo) is kept outside this repo.

## Updating

- Hours: the `.hours` table in `#visit` and `openingHours` in the JSON-LD block.
- Reviews: `.quotes` in `#reviews`. Quote reviewers word for word, first name + last initial.
- New photo: `magick in.jpg -auto-orient -strip -resize '1600x1600>' -quality 78 img/x.webp`
  and the same at `800x800>` for `img/x-800.webp`.
