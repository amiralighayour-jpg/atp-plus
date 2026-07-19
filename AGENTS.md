# ATP+ (سیستم مدیریت)

Static, client-side sales / finance / warehouse / field-sales management system for a sports-supplements distributor. UI is in Persian (Farsi), RTL.

The repo is a set of standalone, self-contained HTML files (inline CSS + vanilla JS). There is **no build system, no package manager, no lockfile, and no backend source** in this repo.

- `index_new.html` — working launcher (links to the English-named panels below). Use this one.
- `index.html` — older launcher that links to Persian-named files which no longer exist (its links are broken).
- `admin.html` — مدیر عامل (CEO): dashboard + reports.
- `sales.html` — مدیر فروش (Sales): orders, invoices, discounts, consignment, customers.
- `finance.html` — مالی (Finance): invoices, settlements, cheques, returns.
- `warehouse.html` — انبار (Warehouse): inventory, deliveries, returns.
- `visitor.html` — ویزیتور (Field visitor): mobile order entry & collections.

## Cursor Cloud specific instructions

### Run
- No install/build step. Serve the folder with any static server and open in a browser:
  - `python3 -m http.server 8000` (run from repo root), then open `http://localhost:8000/index_new.html`.
- Do NOT rely on `index.html` — its panel links point to deleted Persian-named files. Start from `index_new.html`.

### Login / demo behavior (important, non-obvious)
- Each panel is gated by a client-side password stored in `localStorage`. The sales panel (`sales.html`) default password is `12345` (key `atp_mgr_pw`); other panels have their own default passwords. The launcher text on `index_new.html` mentions `1234`, but the actual sales default is `12345`.
- Every panel runs in **DEMO mode** (`حالت نمایشی`) when no Google Apps Script sync URL is configured. Demo mode loads hardcoded sample data from `localStorage` and needs no network/backend.
- In demo mode, most "submit/register" actions are intentionally blocked by a demo guard (`demoGuard()` / `DEMO` checks) and only show a toast like `حالت نمایشی: برای ثبت واقعی ...` — they do NOT persist. This is expected app behavior, not a bug.

### Backend (optional, external)
- Real data sync/persistence uses an externally deployed **Google Apps Script Web App backed by Google Sheets**. There is no source for it in this repo; its `/exec` URL is pasted at runtime into each panel's Settings and stored in `localStorage`. Not required to run or demo the app.

### Lint / test / build
- There are no lint, test, or build tools configured in this repo.
