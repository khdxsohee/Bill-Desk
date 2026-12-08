<div align="center">

  <h1>Bill-Desk</h1>
  <p><strong>Offline-First Business Ledger, Invoicing & Inventory Management PWA</strong></p>



<p>
    <a href="https://khdxsohee.web.app/projects/bill-desk.html"><strong>Live Demo</strong></a> •
    <a href="#key-features">Key Features</a> •
    <a href="#modules--architecture">Modules</a> •
    <a href="#getting-started">Getting Started</a> •
    <a href="#keyboard-shortcuts">Shortcuts</a> •
    <a href="#cloud-sync--backup">Cloud Sync</a> •
    <a href="https://github.com/khdxsohee/Bill-Desk/blob/main/LICENSE">License</a> •
  </p>

</div>

</div>

---

## Overview

**Bill-Desk** is a self-contained, zero-build, offline-first **Business Ledger, Invoicing, and Inventory Management Progressive Web App (PWA)** engineered inside a single-file architecture (`index.html`). Designed for small businesses, wholesalers, retailers, and independent merchants, it combines local-first data persistence via **IndexedDB** with optional multi-device **Cloud Sync**, thermal receipt printing, A4 PDF generation, WhatsApp invoice sharing, and an integrated Import Costing calculator.
<img width="1366" height="729" alt="image" src="https://github.com/user-attachments/assets/e4598b3d-7f5d-4063-9851-e43c894e249c" />

---

## Key Features

### Core Accounting & Invoicing
- **Smart Invoicing Engine:** Auto-incrementing invoice numbering (`INV-0001`), line-item autocomplete linked directly to product inventory, customizable discounts, tax percentages, and automatic conversion of totals into written words.
- **Multi-Format Document Output:**
  - **A4 Print Layout:** Clean, print-optimized business invoices with custom branding, dynamic `PAID` rubber stamps, and payment breakdowns.
  - **80mm Thermal POS Receipts:** Dedicated narrow-format receipt generator (`76mm` print width) for thermal receipt printers.
  - **Direct PDF Export:** Client-side A4 PDF generation powered by `jsPDF` with offline print-to-PDF fallback.
  - **One-Click WhatsApp Sharing:** Formats itemized bills, balances, and due dates into clean WhatsApp messages and opens `wa.me` directly with the buyer's country code.
- **Partial & Full Payment Tracking:** Record multiple installment payments per invoice with dates and notes; invoice statuses dynamically transition between `UNPAID`, `PART-PAID`, `OVERDUE`, and `PAID`.

### Inventory, Suppliers & Costing
- **Automated Stock Control:** Creating or editing an invoice automatically deducts product stock; deleting an invoice restores it. Recording or editing supplier purchases automatically increments inventory levels.
- **Low-Stock Monitoring:** Configurable low-stock thresholds per SKU with instant filtering and alerts.
- **Import Costing Calculator:** Dedicated module to calculate landed import costs—factoring in unit price, quantity, category-based custom duty percentages (editable duty rates), and shipment charges—to compute exact per-piece cost and projected net profit.

### Analytics & Reporting
- **Executive Daybook (Overview):** Real-time KPI cards with month-over-month revenue trends, a 7-day payment sparkline, 6-month paid vs. outstanding bar charts, monthly expense breakdowns, upcoming 7-day due alerts, and top-performing products.
- **Financial Reports:** Period-filtered (`This Month`, `Last Month`, `Last 3M`, `This Year`, `All Time`) **Profit & Loss (P&L)** statements (Revenue, COGS, Gross Profit, Operating Expenses, Net Profit), **Cash Flow Summaries**, **Receivables Aging** (`1–30`, `31–60`, `60+` days past due), and printable A4 financial reports.

### Security, Branding & Portability
- **Local PIN Lock:** Optional 4–6 digit PIN screen hashed via Web Crypto (`SHA-256`) with salt to protect sensitive ledger data on shared devices.
- **Custom Business Branding:** Upload and toggle your **Business Logo**, **Authorized Signature** (with signatory title), and **Company Stamp** directly onto printed invoices and receipts.
- **Command Palette (`Ctrl + K`):** Keyboard-driven quick search across buyers, suppliers, products, invoices, and navigation actions.
- **Responsive Mobile PWA:** Adaptive desktop sidebar rail and mobile bottom navigation bar with quick-create action sheet, dark/light theme toggle, and full-screen home-screen installation.

---

## Modules & Architecture

| # | Module | Description |
| :--- | :--- | :--- |
| **01** | **Overview** | Real-time Daybook dashboard with KPIs, 6-month revenue charts, due alerts, and account statements. |
| **02** | **Buyers** | Customer directory with contact info, credit notes, lifetime invoiced/received stats, and individual ledgers. |
| **03** | **Suppliers** | Vendor register tracking purchase history, total spend, and stock intake records. |
| **04** | **Inventory** | Product catalog with SKU, cost/sale pricing, stock valuation, low-stock badges, and quick restock actions. |
| **05** | **Invoices** | Searchable sales register with status filters (`All`, `Paid`, `Unpaid`, `Overdue`) and bulk CSV export. |
| **06** | **New Invoice** | Interactive invoice builder with live totals, stock auto-matching, and `Save & Print` workflow. |
| **07** | **Expenses** | Operating expense tracker categorized by Rent, Salaries, Utilities, Fuel, Logistics, Bank Charges, etc. |
| **08** | **Reports** | Automated P&L, COGS, Cash Flow, Receivables Aging, and printable business statements. |
| **09** | **Import Costing** | Landed cost and margin calculator with customizable category-wise customs duty rates. |
| **10** | **Settings** | Business profile, logo/signature/stamp manager, currency/tax defaults, PIN lock, and Cloud Sync controls. |

---

## Getting Started

Because **Bill-Desk** has zero build steps and zero external server dependencies, you can run it anywhere:

### 1. Clone the Repository
```bash
git clone [https://github.com/khdxsohee/Bill-Desk.git](https://github.com/khdxsohee/Bill-Desk.git)
cd Bill-Desk

```

### 2. Run Locally

* **Option A (Local Web Server — Recommended for PWA & Service Worker):**
```bash
# Using Python
python -m http.server 8080

# Or using Node.js (npx)
npx serve .

```


Open `http://localhost:8080` in your browser.
* **Option B (Direct File):**
Simply double-click `index.html` to open it directly in Chrome, Edge, Brave, or Safari.

### 3. Install as a Mobile / Desktop App (PWA)

* **Desktop (Chrome / Edge):** Click the **Install** icon in the address bar.
* **Android (Chrome):** Tap **Menu (`⋮`) → Add to Home screen / Install app**.
* **iOS (Safari):** Tap **Share → Add to Home Screen**.

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + K` / `Cmd + K` | Open Quick Search Command Palette |
| `↑` / `↓` | Navigate Command Palette results |
| `Enter` | Execute selected command / Add new line item in invoice |
| `Esc` | Close active modal, drawer, or Command Palette |
| `0–9` / `Backspace` / `Enter` | Enter PIN on the lock screen |

---

## Cloud Sync & Backup

All data is stored locally in your browser's **IndexedDB** (`AL RIZVI ` database across 8 object stores: `buyers`, `invoices`, `products`, `suppliers`, `expenses`, `purchases`, `costing`, and `meta`).

* **JSON Backup & Restore:** Export your entire ledger (including settings, sequences, and costing tables) into a timestamped `.json` file or restore from a previous backup at any time.
* **CSV Export:** Export your filtered or complete invoice register to `.csv` for Excel or Google Sheets.
* **Multi-Device Cloud Sync:** Enter a **Cloud Identity (Email / Device ID)** in **Settings** and toggle **Auto Sync** and **Auto Restore** to continuously synchronize data across devices via Google Apps Script.

---

## Project Structure

```text
Bill-Desk/
├── index.html       # Complete application (UI, CSS design system, IndexedDB engine, PDF/Print/Sync logic)
├── Bill-Desk.png    # App icon & PWA manifest splash asset
├── manifest.json    # Web App Manifest (optional external manifest)
└── README.md        # Project documentation

```

---

