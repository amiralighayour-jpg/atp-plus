# AGENTS.md

## Cursor Cloud specific instructions

### What this is
ATP+ is a **fully static, client-side web app** (Persian / RTL) for managing sales, finance, warehouse, and field-visitor (ویزیتور) operations for a sports-supplements distributor. It is made up of standalone HTML files (`admin.html`, `sales.html`, `finance.html`, `warehouse.html`, `visitor.html`) plus two landing pages. There is **no backend, no package manager, no build step, and no test suite** in this repo — all logic and styling is inline in each HTML file.

### Data & backend model (non-obvious)
- Each panel persists its own state to the browser's `localStorage` (keys like `atp_mgr_*`, `atp_fin_*`, `atpv5_*`). Clearing site data resets a panel.
- When no backend URL is configured, panels run in **DEMO mode** (`DEMO=true`) with seeded sample data (e.g. 5 demo pharmacies), so the app is fully usable end-to-end with zero setup.
- "Real" sync is optional and points at **Google Apps Script web-app URLs** entered in each panel's Settings (⚙️). These are external and not required for local development/testing.
- Default panel passwords are hard-coded in each file (e.g. sales panel default `12345` via `atp_mgr_pw`; the `visitor.html` panel needs no login). Change-password just rewrites the `localStorage` value.

### Running (dev)
Serve the folder over HTTP from the repo root (opening files via `file://` breaks the dynamic manifest/CDN bits). Any static server works; the simplest is Python's built-in one:
- `python3 -m http.server 8000` (run from `/workspace`), then open `http://localhost:8000/index_new.html`.

### Entry point gotcha (important)
- Use **`index_new.html`** as the landing page — its cards link to the real files (`admin.html`, `sales.html`, etc.).
- The legacy **`index.html`** links to Persian-named files (`مدیرعامل.html`, `فروش.html`, …) that **do not exist** in the repo, so its cards 404. Prefer `index_new.html` (or open each panel HTML directly).

### Lint / test / build
None exist. There is no linter, no automated tests, and nothing to build. "Testing" means opening a panel in the browser and exercising a flow (e.g. in the visitor panel: 📋 ویزیت → pick a pharmacy → موفق → ساخت سفارش → add products → تأیید سفارش → ذخیره ویزیت).

### Internet dependency
Some panels lazy-load CDN libraries (Vazirmatn font from Google Fonts; Chart.js and XLSX from cdnjs) only when needed (charts on the admin panel, Excel export). Core flows work offline; only those specific features degrade without internet.
