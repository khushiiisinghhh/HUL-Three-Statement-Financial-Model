# Hindustan Unilever (HUL) | Three-statement financial model

[Download the Excel model](HUL-Three-Statement-Model.xlsx?raw=true)

This Excel model links Hindustan Unilever’s consolidated income statement, balance sheet and cash flow statement. It covers three years of actual results and five years of forecasts. All amounts are in ₹ crore. Financial years end on 31 March.

## Why could cash fall while revenue grows?

The FY2027 forecast shows **8.6% revenue growth and a ₹244 crore fall in cash**. After investing activities, loan and lease repayments, and interest, HUL has ₹9,970.8 crore available before dividends. Projected dividends of ₹10,214.3 crore exceed that amount.

| Metric | FY2026 actual | FY2027 forecast | FY2031 forecast |
| --- | ---: | ---: | ---: |
| Revenue | 64,468 | 70,038 | 85,521 |
| Operating profit before depreciation (EBITDA) | 15,039 | 16,044 | 19,591 |
| Profit from continuing operations | 10,652 | 11,270 | 13,951 |
| Operating cash flow | 10,999 | 11,021 | 14,605 |
| Closing cash and bank balances | 3,248 | 3,004 | 5,582 |

FY2026 also included ₹4,407 crore of profit from discontinued operations following the ice cream demerger. The forecast excludes that one-off profit. Figures are rounded for display.

## Explore the workbook

- **Statements** links net profit to operating cash flow and closing cash to the balance sheet. The balance sheet and cash checks equal zero in all eight years.
- **Assumptions** contains editable forecast drivers and explains the reason for each. FY2027 combines reported first-half results with a second-half estimate.
- **Schedules** calculates working capital, debt repayments, interest on opening debt, capital expenditure and dividends.

## Try a one-day collection delay

In a copy of the workbook, enter `=MEDIAN($C17:$E17)+1` in `Assumptions!F17`. Giving customers one extra day to pay reduces FY2027 cash by about **₹192 crore**. Net profit stays the same because HUL has already recorded the sale.

Check closing cash in `Statements!F29`, profit in `F26` and the balance sheet check in `F43`.

## Sources

The model uses [Screener’s consolidated financial data](https://www.screener.in/company/HINDUNILVR/consolidated/) and HUL’s [annual reports](https://www.hul.co.in/investors/annual-reports-and-performance-highlights/annual-reports/). Historical cash comes from the export’s **Cash & Bank** line. Investments remain separate.

*Independent portfolio project prepared with assistance from OpenAI Codex. Forecasts reflect the model assumptions and are independent of HUL’s guidance.*
