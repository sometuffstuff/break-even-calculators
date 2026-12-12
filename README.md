# Break-even calculators

A single HTML page with two models for a recorder business: **selling** units and **renting** them per trip.

## How to use it

1. Open `break-even-calculators.html` in any modern browser. It needs no installation or internet connection.
2. Set the cost per recorder (Simple or Detailed).
3. Pick the **Selling** or **Rental** tab and edit the inputs. Results update as you type.
4. Use **Input guide** for an explanation of the inputs.

Values are not saved. Reloading the page restores the defaults.

## Cost per recorder

| Mode | What you enter |
|---|---|
| Simple (default) | Total amount spent per recorder, in ₹ |
| Detailed | Supplier price (USD), exchange rate, import duty you cannot reclaim, and freight, clearance and other costs |

`Detailed cost = supplier price × exchange rate × (1 + duty) × (1 + allowance)`

The mode you have selected is the one used in both models. The two modes don't update each other. Both start at about ₹1,02,210.

The allowance is added after duty. Duty is charged on CIF value (cost, insurance and freight), so freight raises it. If you know that extra duty, include it in the allowance.

## Market inputs

**Recorder trips a year** and **our share of trips** appear on both tabs and stay in sync. One trip is one unit on one shipment.

## Selling model

```
Contribution per unit = sale price − cost per recorder − extra cost per unit
Annual profit         = units sold × contribution − fixed cost
Break-even units      = fixed cost ÷ contribution
Units the market gives = market trips × share × recorders replaced per trip
Profit over horizon   = annual profit × years − setup cost
```

It also shows break-even revenue and sale price, the market trips needed to break even, the highest cost (or supplier price) that keeps your target margin, and a table for sale prices from 60% to 140% of yours.

## Rental model

```
Our trips      = market trips × share
Units in pool  = our trips × days out ÷ 365 × spare factor
Capital        = units in pool × cost per recorder
Annual profit  = rent revenue − depreciation − calibration − expected loss
                 − handling − fixed cost
```

It also shows the break-even rent, trips and market share, the cash payback period on the units, and a table for market shares of 10%, 20%, 30%, 50% and 100%.

## Limits

- Profit is before tax, interest and working capital.
- Sale price is entered before GST.
- The unit pool can be a fraction of a unit. Round up when planning purchases.
- The rental model has no one-time setup cost.
- The selling model warns you if units sold exceed what the market gives, but still calculates the profit.
