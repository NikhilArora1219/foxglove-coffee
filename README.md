# Foxglove Coffee Roasters — concept site

A 4-page static brochure site for **Foxglove Coffee Roasters**, a *fictional* specialty
coffee roaster. Built by Arora AI Agency as a Tier-1 reference deliverable.

> **This is a concept/sample build.** Foxglove Coffee Roasters is not a real business.
> Any resemblance to an actual company is coincidental, and the site does not trade on
> a real brand. The contact address uses the reserved `.example` TLD so it cannot
> collide with or bounce against a real domain.

## Live site

https://nikhilarora1219.github.io/foxglove-coffee/

## Pages

| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Hero, brand promise, intro to the roastery |
| Coffee | `coffee.html` | This season's lineup — brochure cards, no e-commerce |
| Our Roastery | `roastery.html` | Story, the people, the roasting process |
| Visit | `visit.html` | Address, hours, illustrated map, contact |

## Build

Pure static HTML + CSS. No build step, no framework, no bundler, no third-party CDN.
A single CSS-only checkbox toggle drives the mobile nav — no JavaScript.

- `styles.css` — shared stylesheet for all pages
- `map.svg` — hand-built illustrated location map (committed asset)
- `.nojekyll` — disables Jekyll processing on GitHub Pages

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.
