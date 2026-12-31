# Petal Money 🌷

A responsive, browser-local personal finance dashboard for tracking daily spending, budgeting, balances and financial habits. Built as an AI-assisted personal portfolio project, using HTML, CSS, and vanilla JavaScript.

## Live Demo

[Launch Petal Money](https://lisfaltfa.github.io/petal-money-finance-tracker/)

## Application Preview

All screenshots use synthetic financial data for demonstration purposes.

### Password Protection
![Login](screenshots/login.png)

### Overview Dashboard
![Overview](screenshots/Overview.png)

### Multiple Wallet Management
![Wallets](screenshots/Wallets.png)

### Daily Spending Tracker
![Daily Spending](screenshots/Daily%20Spending.png)

### Weekly Spending Analysis
![Weekly Report](screenshots/Weekly%20Report.png)

### Budget Management
![Budgets](screenshots/Budgets.png)

### Savings Goals
![Saving Goals](screenshots/Saving%20Goals.png)

## Features

- Income and expense ledger, filtering and CSV export.
- Multiple wallets, opening balances and internal transfers that do not count as new income or expense.
- Daily limits, warning thresholds, excluded categories and individual-day overrides.
- Weekly, monthly and annual reports; needs vs. wants classification.
- Category budgets, savings goals, bill reminders, debt and receivable settlement, and wishlists.
- Password-protected local vault, encrypted JSON backups, password change and automatic lock after 15 minutes of inactivity.

## Run locally

Open index.html in a modern browser that supports Web Crypto in the selected context, or serve the project through localhost. No dependencies or account signup are required. The deployed version must use HTTPS.

## Deploy using GitHub Pages

Upload index.html, style.css, app.js and README.md at the root of a public repository. In Settings → Pages, choose Deploy from a branch, then main and /(root). Save and wait for the Pages deployment.

## Data and security

No data or passwords are included in the repository. Create a unique password of at least 12 characters on first use. The app encrypts records locally using Web Crypto AES-GCM (256-bit key), unique random salt and IV, and PBKDF2-SHA-256 with 600,000 iterations. The key stays in memory during the unlocked session. Password changes do not update older backups, and password recovery is not available.

This is not server-side authentication or a multi-device account system. The website source is publicly accessible; financial records are encrypted at rest in each browser. It does not protect against compromised devices or malicious code executing in the unlocked page. GitHub Pages provides hosting, not a database. Export encrypted backups regularly. CSV exports are readable plaintext. Never upload genuine financial records or backup files to a public repository. The project has not received an independent security audit.

## Portfolio notes

The app demonstrates data categorization, aggregation, data visualization, KPI monitoring, transaction logic, and front-end development. It was developed iteratively with AI assistance. Financial records used for demonstrations should be synthetic.

## Technology

HTML5 · CSS3 · JavaScript · Web Crypto API · Browser localStorage · GitHub Pages
