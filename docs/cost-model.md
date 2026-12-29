# Cost model

How LayerCost turns inputs into a sale price. The implementation is `calculateCost` in [`src/utils/calculator.ts`](../src/utils/calculator.ts).

## Formulas

Print time is `hours + minutes / 60`.

| Result | Formula |
| :--- | :--- |
| Filament | `spoolPrice / spoolWeight * printWeight` |
| Electricity | `printerPower / 1000 * printTime * electricityPrice` |
| Machine wear | `printerPrice / printerLifespanHours * printTime` |
| Labor | `laborMinutes / 60 * hourlyLaborRate` |
| Extras | `additionalCosts` |
| Base cost | Sum of the five rows above |
| Risk cost | `baseCost * (1 + failureRatePercent / 100)` |
| Sale price | `riskCost * (1 + profitMarginPercent / 100)` |

Cost per hour is base cost divided by print time. It excludes the failure buffer and markup.

## Worked example

These inputs produce the figures in the README, the guide and the screenshots.

| Input | Value |
| :--- | ---: |
| Spool price, spool weight | $20, 1000 g |
| Print weight | 120 g |
| Print time | 4 h 30 min |
| Printer power | 280 W |
| Electricity price | $0.17 per kWh |
| Printer price, lifespan | $699, 5000 h |
| Labor | 20 min at $18 per hour |
| Extras | $0.50 |
| Failure rate, markup | 10%, 40% |

| Result | Amount | Share of price |
| :--- | ---: | ---: |
| Filament | 2.4000 | 16.0% |
| Electricity | 0.2142 | 1.4% |
| Machine wear | 0.6291 | 4.2% |
| Labor | 6.0000 | 40.0% |
| Extras | 0.5000 | 3.3% |
| **Base cost** | **9.7433** | |
| Failure buffer | 0.9743 | 6.5% |
| Markup | 4.2871 | 28.6% |
| **Sale price** | **15.0047** | |

Amounts are rounded to two decimals only for display.

## Markup and margin

`profitMarginPercent` is applied on top of cost, so it is a markup. Margin is profit as a share of the sale price.

```text
margin = markup / (100 + markup) * 100
markup = margin / (100 - margin) * 100
```

| Markup entered | Margin on the sale price |
| ---: | ---: |
| 25% | 20.0% |
| 40% | 28.6% |
| 66.7% | 40.0% |
| 100% | 50.0% |

## Failure buffer

The buffer adds a flat percentage to the base cost. That slightly undercharges at high failure rates. If a share `f` of prints fails completely, the break-even buffer is `f / (1 - f)`: 11.1% for a 10% failure rate, and 25% for a 20% rate.

## Fallbacks

- A spool weight of zero or less is treated as 1000 g.
- A lifespan of zero or less is treated as 4000 hours.
- Negative cost results, failure rates and markups are treated as zero.

## Currency conversion

Switching currency converts spool price, printer price, electricity price, labor rate and extras through USD. Converted values are rounded and stored, so repeated switching can drift by small amounts. Electricity keeps three decimals. Lira amounts of 100 or more are rounded to whole lira. Everything else keeps two decimals.

Preset prices are stored in lira. Applying a preset converts its price to the selected currency with the same rates and rounding.

## Not included

VAT, marketplace fees, payment fees, shipping, rent and unsold stock are outside the model.
