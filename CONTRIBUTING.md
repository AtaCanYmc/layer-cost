# Contributing to LayerCost

Bug reports, preset corrections, translations and code are welcome. For a large change, open an issue first so the approach can be agreed before you write it.

## Set up

Fork the repository, clone your fork, then run:

```bash
npm ci
npm run dev
```

Open `http://localhost:5173/layer-cost/`. The supported Node.js versions are listed in the [README](./README.md#run-it-locally).

## Common changes

**Add or correct a preset.** Edit `src/data/presets.ts`. Prices are in Turkish lira. Link a source for the price and power figures in your pull request.

**Change a translation.** Edit `src/i18n/translations.ts`. A new key must be added to `tr`, `en`, `de` and `fr`. A key missing from one language falls back to Turkish.

**Change a formula.** Edit `src/utils/calculator.ts`, then update [the cost model](./docs/cost-model.md), the README example, the guide page and `FormulaBreakdown.tsx`.

**Change the interface.** Reuse the controls in `src/components/ui/` and the `clay-` classes in `src/index.css`. Check light and dark themes, and a phone-sized screen.

## Code conventions

- Use `import type` for type-only imports. `verbatimModuleSyntax` is enabled.
- Avoid `any`.
- Keep calculations in `src/utils/`, not in components.
- Preserve compatibility with data already in users' `localStorage`. See [browser storage](./docs/architecture.md#browser-storage).

## Pull requests

Both commands must pass. CI runs them too.

```bash
npm run lint
npm run build
```

There is no automated test suite yet, so describe what you checked by hand. Include screenshots for visual changes.

Write commit messages as [Conventional Commits](https://www.conventionalcommits.org/). Release Please uses them to choose the next version and write the changelog, so do not edit `CHANGELOG.md` or the version number yourself.

```text
feat(presets): add Prusa CORE One
fix(currency): keep cents when converting to EUR
docs: clarify markup example
```

Pull requests opened by the repository owner merge automatically once CI passes. Open one as a draft to hold it back.

## Conduct

Be respectful and constructive. Harassment or discrimination of any kind is not accepted.
