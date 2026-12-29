# Architecture

LayerCost is a static site with two pages and no backend.

| Page | Source | Purpose |
| :--- | :--- | :--- |
| `/layer-cost/` | `index.html`, `src/` | React calculator |
| `/layer-cost/guide/` | `guide/` | Static HTML and CSS guide in English |

## Data flow

```mermaid
flowchart LR
    Sections["Input sections"] -->|onChange| App["App.tsx state"]
    Presets["presets.ts"] --> App
    Rates["currency.ts"] -->|converts inputs| App
    App <-->|read and write| Storage[("localStorage")]
    App --> Calc["calculateCost"]
    Calc --> Results["Results, chart and formula table"]
    Calc --> Quote["Printable quote"]
```

`App.tsx` owns all shared state and passes it down as props. `calculateCost` is a pure function that runs again whenever an input changes. Components do not calculate prices themselves.

## Browser storage

| Key | Contents |
| :--- | :--- |
| `layercost_inputs_v1` | Current calculator inputs |
| `layercost_profiles_v1` | Saved profiles |
| `layercost_theme_v1` | `light` or `dark` |
| `layercost_lang_v1` | `tr`, `en`, `de` or `fr` |
| `layercost_exchange_rates_v1` | Last fetched rates, based on USD |
| `layercost_exchange_rates_time_v1` | Time of the last fetch, in milliseconds |

A change to the shape of stored data must keep existing values readable, or use a new key and migrate the old one.

## Exchange rates

Rates come from `https://open.er-api.com/v6/latest/USD` and are cached for one hour. If the request fails, the app uses the last cached rates. If there are none, it uses the constants in `src/utils/currency.ts`.

## Offline support

`vite-plugin-pwa` generates the manifest and a Workbox service worker at build time. The worker precaches both pages and their JavaScript, CSS and icons, and updates itself when a new build is deployed. Google Fonts, the guide's screenshots and exchange rates are not precached.

`vite.config.ts` excludes `/guide` from the navigation fallback. Without that rule, the worker could answer a guide URL with the calculator.

The service worker is not active under `npm run dev`. Use `npm run build` and `npm run preview` to test it.

## Release and deployment

- `ci.yml` runs lint and build on pull requests and on pushes to `main`.
- `deploy.yml` publishes `dist/` to GitHub Pages on every push to `main`.
- `auto-merge.yml` merges pull requests once CI passes, if they were opened by the repository owner or are minor and patch updates from Dependabot. Drafts, major updates and changes to workflow files are merged by hand. It then starts the deploy and release workflows.
- `release-please.yml` keeps a release pull request open. Merging it updates `CHANGELOG.md` and the version in `package.json`, then tags the release.

The version shown in Settings is read from `package.json` at build time.
