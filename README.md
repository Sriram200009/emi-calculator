# EMI Calculator for First-Time Car Buyers

See your monthly EMI, total interest and total cost before you commit to a car loan.

## Problem
First-time buyers often see only the monthly EMI and miss what the loan costs in total.

## Who it's for
First-time car buyers comparing loan amounts, rates and tenures.

## Live demo
https://sriram200009.github.io/emi-calculator/

## How it works
- Standard reducing-balance EMI formula, written in plain JavaScript – no AI in the calculation, so results are exact and repeatable.
- One HTML file, no libraries, no data stored or sent anywhere.
- Built with OpenAI Codex, reviewed and tested by me.

## Checked
| Test | Expected | Result |
|---|---|---|
| ₹5,00,000 at 9% for 60 months | EMI ₹10,379.18 · total ₹6,22,750.66 · interest ₹1,22,750.66 | Pass |
| Blank or zero field | Clear error message | Pass |
| Letters in amount box | Clear error message | Pass |

## Limits
- Estimates only. Excludes processing fees, insurance, taxes and other charges.
- Sample values only; not financial advice.

## What's next
- Compare two loan offers side by side – enter each offer's amount, rate, tenure and fees to see which costs less overall.
- Show how the EMI changes when on-road costs such as RTO registration and insurance are added to the loan amount.
