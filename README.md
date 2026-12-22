# BloomLedger

An offline-ready personal budgeting and expense tracker built for both phones and laptops, with accurate two-way Excel (`.xlsx`) sync, custom categories, overspending alerts, interactive weekly/monthly/yearly charts, and cross-device cloud backup.

## Features

- **Offline-first & Installable (PWA):** Works right from your home screen on Android, iOS, and desktop, even without an internet connection.
- **Cross-device Cloud Backup:** Sign in with Google to sync and restore your full history, categories, salaries, and budgets whenever you switch phones or laptops.
- **Custom Categories & Subcategories:** Pre-loaded with **Expenses** (Food, Groceries, Subscriptions, Fun & Entertainment), **Shopping**, **Savings**, **Travel Savings**, **EMI**, and **Invest**—plus unlimited custom main categories and subcategories.
- **Salary & Budget Alerts:** Set monthly salary and category/subcategory budget limits, copy last month's plan in one click, and get real-time near-limit and overspending warnings.
- **Interactive Analytics:** Weekly, monthly, and yearly views with pie/donut breakdowns (main vs. subcategory), budget-vs-actual bars, salary flow charts, and quick jumps to your latest entries.
- **Accurate Two-Way & Multi-Table Excel Sync:** Export multi-sheet `.xlsx` workbooks (`Summary`, `Transactions`, `Budgets`, `Categories`, `Salaries`), download a blank template, or upload messy `.xlsx`/`.xls`/`.csv` files containing **multiple tables** (stacked, side-by-side, or across tabs) with automatic table detection, total-row skipping, smart keyword auto-categorization, a live upload pie chart preview, a `DD/MM/YYYY` / `MM/DD/YYYY` date format selector, per-table/per-row category overrides, and duplicate skipping.
- **Light & Dark Themes:** Playful Gen-Z neo-pop UI with responsive desktop sidebar and mobile thumb-zone navigation.

## Built With

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4, Lucide React, Bricolage Grotesque, Plus Jakarta Sans & JetBrains Mono
- **Charts:** Recharts
- **Excel Import / Export:** SheetJS (`xlsx`)
- **Offline & PWA:** `vite-plugin-pwa` (Workbox service worker + Web App Manifest)
- **Cloud Sync & Auth:** Firebase Authentication (Google Sign-In) & Cloud Firestore (IndexedDB offline persistence)
## Open & Install

- **Live App (Phone & Laptop):** `<paste your published app link here>`

### On Phone
- **Android (Chrome):** Open the live link → tap the **⋮ menu** → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** Open the live link → tap **Share** → **Add to Home Screen** → **Add**.

### On Laptop
- **Chrome / Edge:** Open the live link → click the **Install** icon in the address bar (or **Menu → Install BloomLedger**).

> Sign in with the same Google account on both your phone and laptop to keep your budgets, categories, and transactions synced across devices.
