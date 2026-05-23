# Village Finance — Nifty 100 Analytics SaaS Platform

A production-grade, fully interactive web application for Nifty 100 financial analytics with user authentication and a REST API explorer.

---

## Quick Start

1. Unzip the folder
2. Open `index.html` in any modern browser
3. No build step or server required — runs entirely in the browser

---

## Demo Accounts

| Email | Password | Role | Plan |
|---|---|---|---|
| admin@vf.com | admin123 | Admin | Unlimited |
| demo@vf.com | demo123 | User | Pro |
| test@vf.com | test123 | User | Free |

You can also use the **"Demo login (admin)"** button for instant access.

---

## Features

### Authentication
- Sign in / Sign up with email & password
- Password show/hide toggle
- Enter key submits form
- Role-based access (Admin sees extra nav item)
- Plan badge updates per logged-in user
- Logout returns to auth screen

### Dashboard
- Live API call counter (ticks up every 2.5 seconds)
- Clickable sector ROCE bars → navigates to Companies filtered by that sector
- Pros & Cons tab switcher for HDFC Bank, TCS, Infosys, Wipro
- Plan distribution donut chart (Chart.js)

### Companies
- Sector filter chips (All / IT / Banking / Energy / Pharma / FMCG)
- "Financials" button on each row → navigates directly to that company's data

### Financials
- Company selector (15 companies)
- P&L / Balance Sheet / Cash Flow tabs
- Growing cells highlighted in green
- Line chart for Revenue vs Net Profit trend (Chart.js)

### Growth Analysis
- Metric summary cards
- Grouped bar chart (Sales CAGR vs Profit CAGR)
- Clickable table rows highlight in green

### API Explorer
- 6 REST endpoints — click any to preview JSON response
- Copy API key (reveals and re-masks after 2 seconds)
- Daily usage line chart with total count

### Plans & Billing
- Selectable plan cards
- Current plan highlighted with green border
- Stacked MRR bar chart (Chart.js)

### Admin Panel (Admin only)
- B2B client table with plan badges and status
- System health indicators
- Export CSV toast action

---

## File Structure

```
village-finance/
├── index.html          # Main HTML — all views
├── css/
│   └── style.css       # Full stylesheet with light/dark mode
├── js/
│   ├── data.js         # All Nifty 100 data (companies, P&L, endpoints, etc.)
│   ├── auth.js         # Login, signup, logout logic
│   └── app.js          # All view rendering and Chart.js charts
└── README.md
```

---

## Data Sources

Built from real Nifty 100 data across these sheets:
- `companies.xlsx` — 92 companies with ROCE, ROE, book value
- `profitandloss.xlsx` — Multi-year P&L (1,276 records)
- `balancesheet.xlsx` — Balance sheet data (1,312 records)
- `cashflow.xlsx` — Cash flow statements (1,187 records)
- `analysis.xlsx` — CAGR growth metrics (20 records)
- `prosandcons.xlsx` — Investment pros and cons (16 records)
- `documents.xlsx` — Annual report links (1,585 records)

---

## External Dependencies (CDN)

- [Chart.js 4.4.1](https://www.chartjs.org/) — all charts
- [Tabler Icons 2.44.0](https://tabler.io/icons) — icon font

Both load from CDN; internet connection required for icons and charts.

---

## Customisation

- **Add companies:** Edit the `companies` array in `js/data.js`
- **Add P&L data:** Add entries to `plData` in `js/data.js`
- **Add users:** Edit the `USERS` array in `js/auth.js`
- **Change colours:** Edit CSS variables at the top of `css/style.css`
- **Add endpoints:** Edit the `endpoints` array in `js/data.js`
