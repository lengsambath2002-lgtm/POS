# WePOS

WePOS is a web point-of-sale and back-office app for clinics, pharmacies, beauty shops and cafés in Cambodia. It runs as one HTML file with no build step.

## Run it

Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

Demo login: `admin@wepos.app` / `123456`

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

## Notes

- Data is sample data and is saved only in the browser (localStorage). There is no server yet.
- Printing, KHQR, Telegram alerts and printer discovery are simulated.
