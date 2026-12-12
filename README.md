# Personal Finance & Budget Analytics Dashboard

An interactive portfolio demo for monthly budgeting, expense review, savings tracking, and prepaid purchases. It is a static browser app with no server-side storage or external libraries.

**Portfolio overview and interactive demo:** [Open the project page](https://keshav17625.github.io/personal-finance-budget-analytics-dashboard/project.html)

**Source:** [GitHub repository](https://github.com/keshav17625/personal-finance-budget-analytics-dashboard)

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

Open `index.html` in a modern browser for the standalone dashboard. `project.html` is the portfolio overview and embeds `dashboard.html`. If the browser restricts local file storage, run a local static server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Data

`sample-data.json` contains the same illustrative starting dataset embedded in the dashboard source. Both copies are synthetic and should be kept in sync when changing the starting figures.
