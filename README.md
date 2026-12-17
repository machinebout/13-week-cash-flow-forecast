# 13-Week Cash Flow Forecast: free Excel template and free browser app

A 13-week cash flow forecast answers one question for a small business: **in which week does the bank balance get dangerously low, and by how much?** This repository holds a free template for it, and the link to a free browser app that does the same job without a spreadsheet.

![The forecast grid of the Pro workbook open in Google Sheets, with a sample business](forecast.png)

*The screenshot shows the Pro workbook with a sample business. The free template has the same 13-week grid; you type the weekly totals yourself.*

## What is here

| | |
| :- | :- |
| [`13-week-cash-flow-forecast-lite.xlsx`](13-week-cash-flow-forecast-lite.xlsx) | The free template. One sheet: 13 weekly columns, cash in, cash out, closing balance, a safety buffer check, a summary of the lowest week, and a chart. Standard `.xlsx`, no macros. |
| [Lowpoint, the browser app](https://machinebout.github.io/lowpoint/) | Free. Enter invoices, bills, payroll and rent; it shows the balance week by week and names the week you run short. Runs entirely in your browser: nothing is uploaded, no sign-up. |
| [How to fill in the template](https://machinebout.github.io/lowpoint/13-week-cash-flow-forecast-template/) | A plain guide: what goes in each row, the mistakes that make a forecast wrong, and a weekly routine of about 20 minutes. |
| [Worked example](https://machinebout.github.io/lowpoint/13-week-cash-flow-forecast-example/) | The sample business week by week: the week that drops below the buffer, why a monthly forecast misses it, and two ways to fix it. |
| [Cash runway calculator](https://machinebout.github.io/lowpoint/cash-runway-calculator/) | Months and weeks of cash left, the date it runs out, and what a cost cut or sales increase changes. |
| [Can I make payroll?](https://machinebout.github.io/lowpoint/payroll-cash-check/) | A two-minute check of the balance after payroll day in the worst, expected and best case. |
| [Days cash on hand calculator](https://machinebout.github.io/lowpoint/days-cash-on-hand-calculator/) | How many days your cash covers your operating costs with no money coming in, and the cash needed to reach a target. |
| [DSO](https://machinebout.github.io/lowpoint/dso-calculator/), [DPO](https://machinebout.github.io/lowpoint/dpo-calculator/) and [DIO](https://machinebout.github.io/lowpoint/dio-calculator/) calculators | Days to get paid, days you take to pay and days stock sits, each with the cash one day is worth. |
| [Cash conversion cycle calculator](https://machinebout.github.io/lowpoint/cash-conversion-cycle-calculator/) | DIO + DSO - DPO: the days between paying suppliers and being paid, and the cash tied up in working capital. |
| [Cash flow forecast for UAE businesses](https://machinebout.github.io/lowpoint/cash-flow-forecast-uae/) | Where VAT, corporate tax, rent cheques and payroll go in the forecast. |

## How to use the template

1. Download `13-week-cash-flow-forecast-lite.xlsx` and open it in Excel, or upload it to Google Drive and open it with Google Sheets.
2. Type your **bank balance today** as the opening balance, and the smallest balance you are comfortable with as the **buffer**.
3. For each of the 13 weeks, type the cash you expect to **receive** (by the date customers actually pay, not the invoice date) and the cash you expect to **pay** (suppliers, payroll, rent, tax, loan repayments).
4. Read the summary: the lowest closing balance, the week it happens, and every week that falls below your buffer.
5. Once a week, replace the week that just ended with what really happened and add one new week at the end.

## Why 13 weeks

Thirteen weeks is one quarter. It is long enough to see a payroll run, a tax payment and a slow-paying customer land in the same week, and short enough that the numbers are still based on real invoices and bills instead of guesses. A monthly forecast hides the problem: a month can end with money in the bank and still have a week in the middle where payroll does not clear.

## What was checked

- Every formula in the template was recalculated with an independent open-source formula engine and compared with a separate model written in Python, on the shipped sample and on randomly generated businesses. All values matched.
- The Pro workbook (below) was also opened in Google Sheets and gave the same numbers.
- Not checked: the files have not been opened in desktop Excel by the publisher. They are plain `.xlsx` files that use only common functions. If something does not calculate for you, please [open an issue](../../issues).

## Lowpoint Pro

The free template makes you add up each week by hand. [**Lowpoint Pro**](https://machinebout.gumroad.com/l/lowpoint-cash-flow-forecast) (US$29, one-time) is two files:

- **The Pro workbook** adds an invoice schedule and a bill schedule of 100 rows each: you list every invoice and bill once with its date, and the workbook places each one in the right week by itself, together with repeating costs such as payroll and rent.
- **The Pro app** is a single HTML file that runs offline in your browser. It adds a stress test (customers pay 1 to 4 weeks late, money in 10% to 50% lower, an unexpected cost in a week you choose), forecast files you can save and reopen, and a print layout.

Full refund if either file does not open or calculate for you.

## Licence

The free template in this repository is released under the MIT licence: use it, change it and share it. This is a planning tool, not financial advice.
