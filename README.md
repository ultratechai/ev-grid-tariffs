# EV charging grid tariffs: Finland and the Netherlands

Open data on what the electricity grid costs for an EV charging site, taken from the price lists of 16 Finnish and 6 Dutch network companies.

**Compare online:** https://ultratechai.github.io/ev-grid-tariffs/

- `tariffs.csv` and `tariffs.json`: base price, power price, energy price, minimum billed power, how the peak is measured, and the source of every price list
- Prices exclude VAT, electricity tax and reactive power
- Checked 19 December 2026. New price lists often start in January, so check the source before you rely on a number

Yearly cost = base x 12 + power price x max(peak, minimum) x 12 + energy price x kWh

Found an outdated tariff? Open an issue.

For payback, IRR and break-even price of a whole site, see the free [CPO ROI calculator](https://cporoi.com/calculator?utm_source=github&utm_medium=readme&utm_campaign=grid).

Made by [UltraTechAI OÜ](https://ultratechai.net) (Tallinn, Estonia). Code: MIT. Data compilation: CC BY 4.0.
