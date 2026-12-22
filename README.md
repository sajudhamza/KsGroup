# KS Hospitality Group — website

Source for [kshospitalitygroup.com](https://www.kshospitalitygroup.com): a single-page React site built with Vite, hosted on AWS Amplify.

## Run it

```bash
npm install
npm run dev
```

Opens at `http://localhost:5174`. `npm run build` writes the static site to `dist/`; `npm run preview` serves that build.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | Vite entry page: meta tags, fonts, splash screen |
| `src/main.jsx`, `src/App.jsx` | React mount and the page switch (`?page=portfolio`, `?page=team`, …) |
| `src/data.js` | All site content: brand copy, contact details, properties, categories, team, press |
| `src/styles.css` | All styling and the responsive breakpoints (1024 / 768 / 480 px) |
| `src/components/Parts.jsx` | Shared UI: top nav, logo plate, photo, property card, footer |
| `src/pages/Home.jsx` | Homepage |
| `src/pages/Pages.jsx` | Portfolio, The Group, Team, Press, Property detail, Contact |
| `src/pages/Technology.jsx` | Technology overview: one card per in-house app |
| `src/pages/RateIntel.jsx`, `src/lib/rateIntel.js` | RateIQ: compares a hotel's nightly rates with competitors |
| `src/pages/Rostering.jsx`, `src/lib/rostering.js`, `src/lib/hotelRostering.js` | Smart Rostering for restaurants and for hotels |
| `src/components/VoiceAssistant.jsx`, `src/lib/voiceAssistant/` | On-site assistant: answers from `data.js` by keyword matching, with browser speech input and output |
| `workers/liteapi-proxy.js` | Cloudflare Worker that RateIQ calls; it holds the liteAPI key as a secret |
| `public/img/` | Photos and logos, served at `/img/…` |
| `public/maine-grill/` | Built copy of The Maine Grill site, served at `/maine-grill/` |
| `public/phd-terrace/` | Standalone "Open for Events" landing page, served at `/phd-terrace/` |
| `scripts/` | Build step that refreshes `public/maine-grill/` |
| `amplify.yml` | Amplify build settings and the `/maine-grill` redirects |

## Editing content

Properties, team, press and contact details all live in `src/data.js`. Images go in `public/img/` and are referenced as `/img/your-file.jpg`.

Colours are CSS variables at the top of `src/styles.css` (`--bg`, `--cream`, `--accent`, `--accent-2`).

## The Maine Grill microsite

The Maine Grill is a separate project kept next to this one in `../The-Maine-Grill`. `npm run dev` and `npm run build` first run `scripts/prepare-microsites.py`, which builds that project with the base path `/maine-grill/` and copies the result into `public/maine-grill/`.

When the source folder is missing, as it is on Amplify, the script keeps the copy already committed in `public/maine-grill/`. So after changing The Maine Grill, run a build here and commit the updated `public/maine-grill/`.

## RateIQ and the liteAPI key

RateIQ never holds the liteAPI key. The browser calls the Cloudflare Worker in `workers/liteapi-proxy.js`, which adds the key from its `LITEAPI_KEY` secret and only answers the KS site origins. The Worker is deployed by hand from the Cloudflare dashboard; the steps are at the top of that file. Its URL is set as `PROXY` in `src/lib/rateIntel.js`.

## Deploy

Pushing to `main` triggers Amplify, which runs `npm ci` and `npm run build` and publishes `dist/`. `node_modules/` and `dist/` are not committed.

## Known gap

The contact form on the Contact page does not send anything yet; the email links beside it do work.
