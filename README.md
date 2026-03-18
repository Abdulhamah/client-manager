# InvestDesk — Client Portfolio Manager

A browser-based portfolio management platform for stock market investors — manage clients, track holdings, monitor P&L, and watch live prices all in one place.

**Made by Abdulrazzak Kouwider**

---

## Live Demo

Open `client-manager.html` in any modern browser. No internet required — all data is saved locally via localStorage.

---

## Features

- **Dashboard** — AUM overview, top clients by value, risk distribution chart, live price panel, recent transactions feed
- **Client Grid** — Searchable, filterable cards with hover-reveal Edit & Delete buttons
- **Client Detail** — Full profile with holdings table, allocation bars, transaction history, and P&L stats
- **Live Stock Prices** — Simulated real-time prices for AAPL, MSFT, GOOGL, AMZN, TSLA, NVDA, META, NFLX — updating every 3 seconds
- **Add / Edit / Delete Clients** — Full CRUD via modal forms. Edit and Delete buttons appear on every card on hover
- **Add / Delete Positions** — Add holdings per client, with weighted average cost basis merging. Delete any position from the holdings table
- **Transaction Log** — Log BUY and SELL transactions per client with date, ticker, shares, and price
- **Persistent Storage** — All data survives page refreshes via localStorage
- **6 Pre-seeded Clients** — Ready-to-use demo data across risk profiles and client types

---

## Pre-seeded Clients

| Client | Type | Risk | Status |
|---|---|---|---|
| Sarah Chen | Individual | Aggressive | Active |
| Marcus Williams | Individual | Moderate | Active |
| Apex Capital LLC | Corporate | Conservative | Active |
| Dr. James Park | Individual | Moderate | Active |
| Pinnacle Fund | Institutional | Aggressive | Active |
| Linda Torres | Individual | Conservative | Inactive |

---

## Design

- Bright light theme with vibrant indigo/violet accent colors
- Color-coded risk badges (blue = Conservative, orange = Moderate, red = Aggressive)
- Colorful sidebar with white text on indigo background
- Smooth hover effects, card lift animations, and live pulse indicator

---

## Tech Stack

- Pure HTML / CSS / JavaScript — zero frameworks, zero dependencies
- `localStorage` for all data persistence
- `setInterval` for live price simulation

---

## Project Structure

```
client-manager/
├── client-manager.html   # full app in one file
└── README.md
```
