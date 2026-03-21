<div align="center">

<img src="https://img.shields.io/badge/NexusCRM-Real%20Estate%20Platform-7c3aed?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMi41IiB2aWV3Qm94PSIwIDAgMjQgMjQiPjxwYXRoIGQ9Ik0zIDlsOS03IDkgN3YxMWEyIDIgMCAwIDEtMiAySDVhMiAyIDAgMCAxLTItMnoiLz48cG9seWxpbmUgcG9pbnRzPSI5IDIyIDkgMTIgMTUgMTIgMTUgMjIiLz48L3N2Zz4=" alt="NexusCRM"/>

# NexusCRM

**A fully-featured, zero-dependency Real Estate CRM — delivered as a single HTML file.**

[![HTML](https://img.shields.io/badge/HTML-Single%20File-e34f26?style=flat-square&logo=html5&logoColor=white)](src/NexusCRM_Dashboard.html)
[![CSS](https://img.shields.io/badge/CSS-Vanilla-1572b6?style=flat-square&logo=css3&logoColor=white)](src/NexusCRM_Dashboard.html)
[![JavaScript](https://img.shields.io/badge/JS-Vanilla%20ES6-f7df1e?style=flat-square&logo=javascript&logoColor=black)](src/NexusCRM_Dashboard.html)
[![Storage](https://img.shields.io/badge/Storage-localStorage-10b981?style=flat-square)](src/NexusCRM_Dashboard.html)
[![License](https://img.shields.io/badge/License-MIT-8b5cf6?style=flat-square)](LICENSE)

[**→ Download & Open**](src/NexusCRM_Dashboard.html) · [**Features**](docs/FEATURES.md) · [**Modules**](#modules) · [**Getting Started**](#getting-started)

</div>

---

## What is NexusCRM?

NexusCRM is a comprehensive CRM dashboard purpose-built for real estate teams. It covers the entire sales lifecycle — from first contact to final booking — across 8 fully interconnected modules. Everything runs in a single HTML file with no server, no npm install, no build step. Just open it in a browser and start working.

All data is stored in the browser via `localStorage` and persists across sessions.

---

## Getting Started

1. **Download** [`src/NexusCRM_Dashboard.html`](src/NexusCRM_Dashboard.html)
2. **Open** it in any modern browser (Chrome, Firefox, Edge, Safari)
3. **Sign up** on the login screen with your name, email, and password
4. **Start adding data** — the dashboard updates live as you go

That's it. No installation required.

---

## Modules

| Module | Description | Key Fields |
|---|---|---|
| 👤 **Contacts** | Leads, clients, and prospects | Name, Email, Mobile, Status, Owner + optional Aadhar, PAN, Photo |
| 🏢 **Companies** | Organizations and accounts | Name, Domain, Tier, Owner + optional GSTIN, PAN, Logo |
| 💼 **Deals** | Sales pipeline management | Stage, Amount, Closing Date, Priority |
| ✅ **Tasks** | Activity and follow-up tracking | Title, Priority, Due Date, Activity Type |
| 🏗️ **Projects** | Real estate project registry | Name, Location, Type, Total Units + optional RERA |
| 📦 **Inventory** | Unit-level property tracking | Unit No, Tower, Block, BHK, Price, Status |
| 🤝 **Negotiations** | Price negotiation workflow | Quoted/Negotiated Price, Discount, Approval chain |
| 📅 **Bookings** | Booking and agreement tracking | Booking Date, Amount Paid, Payment Plan, Status |

---

## Features

### 📊 Live Dashboard Analytics
- **KPI cards** — Contacts this month, Deals Won, Deals Lost, Tasks Closed — all from real data with month-over-month trend %
- **Open Deals by Stage chart** — live bar chart built from actual deal records
- **Revenue Won by Month chart** — sums Closed Won deal amounts per month for the current year
- Revenue trend automatically calculated vs previous month

### 🔐 Authentication
- Full login screen (name, email, password) with validation
- Session persisted in localStorage across reloads
- Logged-in user auto-populated in all owner/approver dropdowns across every module
- Sign Out from the topbar profile panel

### ➕ Add Fields System
Every create modal has two layers of optional fields:
- **Top-right "Add Fields" button** — module-specific extras (e.g. Aadhar Number, PAN, Upload Photo for Contacts)
- **Per-section "+ Add field" button** — section-level extras (e.g. Date of Birth, Gender, LinkedIn)
- Each added field has a **✕ remove button** to take it back out

### 🔍 Advanced Filters
Available on all 8 modules with field-aware conditions:
- **Text** — contains, does not contain, starts with, ends with, is empty…
- **Status** — is, is not, is any of, is none of (with module-specific options)
- **Date** — before, after, between, today, this week, this month, last month
- **Number** — equals, greater than, less than, between
- **Owner** — is / is not (from the live users list)
- AND / ANY logic toggle when multiple filters are active
- Active filter count badge on the Filters button

### 📈 Fullscreen Charts
Click the expand icon on any dashboard chart to open a fullscreen modal with 7 chart types:
Column · Bar · Line · Area · Pie · Donut · Table

### Other
- **Grid & List view** toggle on every module
- **Bookmarks** — save any record for quick sidebar access
- **Import / Export** modal with file picker per module
- **Org Selector** — 15 Indian cities in the topbar (Hyderabad, Bangalore, Mumbai, Chennai, Delhi, Pune, Kolkata, Ahmedabad, Jaipur, Kochi, Visakhapatnam, Surat, Lucknow, Nagpur, Indore)
- **Collapsible sidebar** with icon-only mode
- **Status selector** — Available, Break, Lunch, Meeting, Training, Unavailable
- **Notifications panel**
- **Settings page** — General, Profile, Notifications, Security, Integrations, Billing

---

## Project Structure

```
NexusCRM/
├── src/
│   └── NexusCRM_Dashboard.html   ← The entire application (single file)
├── docs/
│   └── FEATURES.md               ← Detailed feature documentation
├── assets/
│   └── (add screenshots here)
├── README.md
└── .gitignore
```

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | Vanilla HTML/CSS/JS | Zero dependencies, works everywhere |
| Persistence | `localStorage` | No backend needed |
| Fonts | DM Sans + Fraunces | Clean UI + display contrast |
| Architecture | Single file | Download once, run anywhere |

---

## Data & Privacy

All data is stored **only in your browser's localStorage**. Nothing is sent to any server. Clearing browser data will clear the CRM data. For a shared team setup, host the HTML file on any static server.

---

## License

MIT — free to use, modify, and distribute.

---

<div align="center">
  <sub>Built with 💜 — NexusCRM v1.0 · 2026</sub>
</div>
