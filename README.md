# Personal Finance & Budget Analytics Dashboard

An interactive portfolio demo for monthly budgeting, expense review, savings tracking, and prepaid purchases. It is a static browser app with no server-side storage or external libraries.

## Demo privacy

- Every amount, date, transaction, and item in this public demo is fictional sample data.
- Edits are saved in the visitor's browser only. No account, tracking script, or network API is used by the dashboard.
- Browser storage uses a demo-specific key so it does not reuse the private dashboard's saved data when opened in the same browser.
- The source workbook, personal screenshots, private transaction history, and backups are not part of this project.
- Do not add real financial data to this public repository.

## Features

- Monthly income, expense, savings, and cash remaining summary
- Planned versus actual comparisons by category
- Editable transactions and budget assumptions
- Recurring expense summaries
- Prepaid purchases with duration and monthly consumption estimates
- Month-specific category plan overrides
- Dark mode, JSON backup and restore, and adding future months

## Run locally

Open `index.html` in a modern browser. If the browser restricts local file storage, run a local static server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Data

`sample-data.json` contains the same illustrative starting dataset embedded in `index.html`. The dashboard runs from its embedded sample so it works as a single static page. Both copies are synthetic and should be kept in sync when changing the starting figures.

## Portfolio summary

Built an interactive budgeting dashboard that brings monthly planning and actual spending into one view. The demo includes category-level budget variance, transaction entry, savings tracking, recurring costs, and prepaid expense estimates. The published version uses fictional data for privacy.

## LinkedIn post draft

I built a monthly finance dashboard to make budgeting and spending review easier to follow.

It brings together:
- planned vs. actual spending by category
- monthly income, expenses, savings, and remaining cash
- recurring expenses and prepaid purchases
- editable budgets and transaction records

The public demo uses fictional sample data. The project helped me turn a day-to-day finance workflow into a practical analytics tool, with privacy built into the public version.

Live demo: [add the published URL]

Project source: [add the GitHub URL]

#Finance #FinancialAnalysis #FPandA #Analytics #PortfolioProject
