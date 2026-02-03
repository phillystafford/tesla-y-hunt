# Model Y Hunt (Ireland)

A tiny **offline-friendly** shortlist viewer for used Tesla Model Y listings.

- Data lives in `cars.json`
- UI lives in `index.html`

## How to use

### Option A (no hosting)

1. Download this repo as a zip
2. Unzip it
3. Open `index.html` in your browser

### Option B (GitHub Pages)

You *can* enable GitHub Pages later if you want a shareable URL. No backend required.

## How ranking works

A simple heuristic score (0–100) based on:

- lower price
- lower mileage
- newer year

Treat it as triage, not truth.

## Adding listings

Edit `cars.json` and add objects with:

- `title`, `year`, `trim`
- `price_eur`
- `mileage_km` (preferred) + original `mileage_value`/`mileage_unit`
- `warranty_text`, `seller_type`, `location`
- `url`

---

Created for Philly.
