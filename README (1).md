# WePOS

WePOS is a web point-of-sale and back-office app for clinics, pharmacies, beauty shops and cafés in Cambodia. It runs as one HTML file with no build step.

## Run it

Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

Demo logins (tap a card on the sign-in page to fill them in):

| Role | Email | Password | Can open |
|---|---|---|---|
| Super admin | `superadmin@wepos.app` | `admin123` | Platform console: shops, plans, billing |
| Shop admin | `admin@wepos.app` | `123456` | Everything in the shop |
| Manager | `manager@wepos.app` | `123456` | Sales, orders, customers, items, stock, suppliers, expenses, attendance, rentals, reports, refunds |
| Cashier | `cashier@wepos.app` | `123456` | Sales, orders, customers, refunds |
| Doctor | `doctor@wepos.app` | `123456` | Sales, orders, clinic visits and prescriptions, reports |
| Nurse | `nurse@wepos.app` | `123456` | Sales, orders, customer registration, stock |
| Inactive cashier | `vanna@wepos.app` | `123456` | Blocked: shows the inactive-account message |

What each role can open comes from Staff → Roles & access, so changing a role there changes these accounts too.

## Modules

- **Sales:** product grid, barcode entry, café drink options, cart with customer and discount; cash (with change in $ and ៛), KHQR or card payment.
- **Printing:** Khmer/English receipt with queue number, cup labels and A4 invoice.
- **Orders:** history, date filter, refunds, CSV export.
- **Clinic:** customer registration, visits with ICD-10 diagnoses, prescriptions with dosing schedule.
- **Items:** categories and usage types.
- **Stock:** in/out/adjustments with purposes, item history, expiry alerts, stock report.
- **Suppliers and expenses:** invoices, invoice images, partial payments, invoice preview.
- **Staff:** users, roles and module access.
- **Attendance:** calendar, scan in/out, split shifts and overtime.
- **Payroll:** built from attendance, with extra amounts.
- **Rentals:** buildings, floors, rooms, tenants, utility rates, meter readings, monthly bills and invoices.
- **Reports:** sales, diagnoses, clinic activity, staff attendance.
- **Notifications and settings:** profile, password, bill header and logo, signature and seal, footer and Wi-Fi password, default items, VAT, exchange rate, bank, printer, Khmer/English.

## Super admin console

The platform owner signs in to a separate console with these pages:

- **Overview:** MRR, sales across all shops, unpaid subscriptions, recent activity.
- **Shops:** add, edit, suspend or reactivate shops, extend trials, change plans, turn modules on or off per shop, and open a shop to see it as its owner.
- **Plans:** price, user and branch limits, included modules.
- **Billing:** monthly subscription invoices, mark paid, CSV export.
- **Platform team:** owner, support and finance roles.
- **Audit log and settings:** trial length, support contacts, an announcement banner shown in every shop, and super-admin sign-in.

The console controls the shop running in this app: modules turned off disappear from its menu, a suspended shop can't sign in, and the announcement banner appears on its pages.

## Notes

- Data is sample data and is saved only in the browser (localStorage). There is no server yet.
- Printing, KHQR, Telegram alerts and printer discovery are simulated.
