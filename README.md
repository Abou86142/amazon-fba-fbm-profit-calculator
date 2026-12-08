# Amazon FBA vs FBM Profit Calculator

Compare **Fulfillment by Amazon (FBA)** and **Fulfilled by Merchant (FBM)** for the same product. Enter your selling price, Amazon referral fee, and fulfillment costs in marketplace currency. The calculator shows per-unit and monthly profit, margin, an ROI estimate, and the gross break-even selling price in USD.

**[Use the live calculator on Only Best Tools](https://www.onlybesttools.com/p/amazon-fba-vs-fbm-profit-calculator.html)**

## Run the standalone calculator

Open `index.html` in a modern browser. To test browser sharing and storage through a local origin, run the following from the repository folder and open [localhost:8000](http://localhost:8000/).

```sh
python -m http.server 8000
```

The calculation starts with zero business inputs. Choose a marketplace, enter your own costs, and compare the two methods. Use the current marketplace currency for all inputs. For non-USD marketplaces you can enter your own USD exchange rate or refresh the daily rate. Saved scenarios stay in the current browser. A share link contains the entered assumptions in its URL fragment.

### Inputs to prepare

| Shared costs and assumptions | FBA costs | FBM costs |
| --- | --- | --- |
| Price, landed product cost, tax, referral fee, ads, return allowance, other costs, monthly units | Amazon fulfillment, inbound shipping, per-unit storage | Merchant shipping and handling |

## Worked example

Select **UK**, set the exchange rate to **1 GBP = 1.25 USD**, and enter the following example. These figures are for checking the calculator.

- Selling price £120 including 20% tax, landed cost £40, 10% referral fee and 5% return allowance.
- Ads £2 and other costs £1 per unit. Estimate 10 sales for the month.
- FBA costs £8 fulfillment, £2 inbound shipping, and £1 storage.
- FBM costs £9 shipping and £3 handling.

| Result | FBA | FBM |
| --- | ---: | ---: |
| Profit per unit | $35.00 | $33.75 |
| Monthly profit | $350.00 | $337.50 |
| Gross break-even price | $98.78 | $100.61 |

The calculator subtracts tax from gross revenue when applicable, models referral and return percentages on the gross selling price, then subtracts common and method-specific costs. Positive margins depend on the accuracy of the assumptions. The break-even figure is unavailable if the modeled percentage deductions leave no positive contribution toward fixed per-unit costs.

## Data and external services

Calculations run in the browser without an account. The exchange-rate button contacts [ExchangeRate-API](https://www.exchangerate-api.com/) to fetch rates. The PDF button loads jsPDF from jsDelivr on demand. Core calculations work with the built-in estimate or a manual rate when those services are unavailable.

Keep estimates grounded in your category, product dimensions, marketplace, and current fees. [Amazon fee estimator](https://sell.amazon.com/pricing/estimate) · [Only Best Tools guide to Amazon FBA vs FBM](https://www.onlybesttools.com/2026/12/blog-post_461.html)
