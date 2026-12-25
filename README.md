# EV charging grid tariffs: Finland and the Netherlands

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25445864.svg)](https://doi.org/10.5281/zenodo.25445864)

Open data on what the electricity grid costs for an EV charging site, taken from the price lists of 16 Finnish and 6 Dutch network companies.

**Compare online:** https://ultratechai.github.io/ev-grid-tariffs/

- `tariffs.csv` and `tariffs.json`: base price, power price, energy price, minimum billed power, how the peak is measured, and the source of every price list
- Prices exclude VAT, electricity tax and reactive power
- Checked 19 December 2026. New price lists often start in January, so check the source before you rely on a number

Yearly cost = base x 12 + power price x max(peak, minimum) x 12 + energy price x kWh

Cite as: UltraTechAI OÜ (2026). Electricity grid tariffs for EV charging sites in Finland and the Netherlands (2026.12). https://doi.org/10.5281/zenodo.25445864

Found an outdated tariff? Open an issue.

For payback, IRR and break-even price of a whole site, see the free [CPO ROI calculator](https://cporoi.com/calculator?utm_source=github&utm_medium=readme&utm_campaign=grid).

Made by [UltraTechAI OÜ](https://ultratechai.net) (Tallinn, Estonia). Code: MIT. Data compilation: CC BY 4.0.

Privacy: the comparison page loads a cookieless visit counter from ultratechai.net (`/t/s.js`: page path, referrer, UTM tags and whether the visit lasted over 10 seconds or scrolled past half the page; no cookies, no local storage). The CSV and JSON files contain no tracking.
