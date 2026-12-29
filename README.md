<div align="center">

<img src="./docs/banner.png" alt="LayerCost, a 3D printing cost calculator" width="100%" />

# LayerCost

Work out what a 3D print costs you and what to charge for it.

[![CI](https://github.com/AtaCanYmc/layer-cost/actions/workflows/ci.yml/badge.svg)](https://github.com/AtaCanYmc/layer-cost/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/AtaCanYmc/layer-cost)](https://github.com/AtaCanYmc/layer-cost/releases)
[![License: MIT](https://img.shields.io/github/license/AtaCanYmc/layer-cost)](./LICENSE)

**[Open the calculator](https://atacanymc.com.tr/layer-cost/)** · [Guide](https://atacanymc.com.tr/layer-cost/guide/) · [Cost model](./docs/cost-model.md) · [Architecture](./docs/architecture.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/desktop-dark.webp" />
  <img src="./docs/screenshots/desktop-light.webp" alt="LayerCost with printer inputs on the left and a recommended price of $15.00 with its cost breakdown on the right" />
</picture>

LayerCost is a browser app for makers and print farms. Enter the numbers from your slicer and it returns a sale price with every cost behind it: filament, electricity, machine wear, labor, extras, failure buffer and markup. It has no backend. Your inputs stay in your browser, and the app works offline after the first visit.

## Contents

- [Features](#features)
- [How the price is built](#how-the-price-is-built)
- [Run it locally](#run-it-locally)
- [Project layout](#project-layout)
- [Deployment](#deployment)
- [Data and network use](#data-and-network-use)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Live breakdown.** The price, chart and formula table update as you type.
- **Presets.** 13 printers from Bambu Lab, Creality, Prusa, Elegoo and Anycubic, and 8 materials. All values are editable.
- **Four currencies.** TRY, USD, EUR and GBP. Switching converts every monetary input at the latest cached rate.
- **Four languages.** Turkish, English, German and French, detected from the browser.
- **Profiles.** Save setups by name and move them between devices as a JSON file.
- **Quotes.** Print a client quotation or save it as a PDF, with internal costs hidden by default.
- **Installable.** Runs as a standalone app on desktop and mobile, in light or dark theme.

Preset prices are reference values stored in Turkish lira and converted to your currency when applied. Local prices differ, so replace them with what you paid.

## How the price is built

For a 120 g PLA part that prints in 4 h 30 min on a 280 W printer:

| Layer | Calculation | Amount |
| :--- | :--- | ---: |
| Filament | $20 ÷ 1000 g × 120 g | $2.40 |
| Electricity | 0.28 kW × 4.5 h × $0.17 | $0.21 |
| Machine wear | $699 ÷ 5000 h × 4.5 h | $0.63 |
| Labor | 20 min ÷ 60 × $18 | $6.00 |
| Extras | flat amount | $0.50 |
| **Base cost** | | **$9.74** |
| Failure buffer | 10% of base cost | $0.97 |
| Markup | 40% of base cost plus buffer | $4.29 |
| **Sale price** | | **$15.00** |

The percentage the app labels "profit margin" is a markup on cost. A 40% markup is 28.6% of the sale price. [The cost model](./docs/cost-model.md) covers the formulas, fallbacks and the conversion between the two.

## Run it locally

Requires Node.js 22.13 or later in the 22.x line, or 24 and later.

```bash
git clone https://github.com/AtaCanYmc/layer-cost.git
cd layer-cost
npm ci
npm run dev
```

Open `http://localhost:5173/layer-cost/`. The path matters because the app is built for a subdirectory.

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Starts the Vite dev server |
| `npm run lint` | Runs ESLint |
| `npm run build` | Type-checks, then builds to `dist/` |
| `npm run preview` | Serves `dist/`, including the service worker |

## Project layout

```text
index.html          Calculator entry page
guide/              Static guide page, published at /guide/
src/
  App.tsx           State, persistence and layout
  components/       Input sections, results and dialogs
  components/ui/    Shared form controls
  data/presets.ts   Printer and material presets, default inputs
  i18n/             Translations
  types/            Shared types
  utils/            Cost calculation and exchange rates
public/             Icons and social image
docs/               Cost model, architecture and screenshots
```

Built with React 19, TypeScript 6, Vite 8, Tailwind CSS 4 and vite-plugin-pwa. [Architecture](./docs/architecture.md) explains how the pieces fit together.

## Deployment

Every push to `main` builds the site and publishes it to GitHub Pages through [`deploy.yml`](./.github/workflows/deploy.yml). To host a fork under another path, change `base` in [`vite.config.ts`](./vite.config.ts) and the canonical and `og:` URLs in `index.html` and `guide/index.html`.

## Data and network use

Inputs, profiles and preferences are kept in `localStorage`. There is no analytics. The app makes two kinds of third-party request, and neither includes your inputs:

- Exchange rates from `open.er-api.com`, at most once an hour.
- Fonts from Google Fonts.

Clearing site data deletes your profiles. Export a backup from the Profiles dialog first.

## Contributing

Bug reports, preset corrections and translations are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request, and [SECURITY.md](./SECURITY.md) before reporting a vulnerability.

## License

[MIT](./LICENSE)
