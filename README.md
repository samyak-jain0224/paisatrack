# PaisaTrack

PaisaTrack is a local-first personal finance and group expense tracker.

## Included
- Personal income and expense entries in INR, USD, EUR and GBP
- Monthly budgets and transaction CSV export
- Group creation, member management, equal/custom/percentage expense splits
- Group balances and manual settlement tracking
- UPI payment intent launching and manual payment records
- Savings goals with contributions
- Recurring transaction templates with a manual "Record now" action
- Analytics summaries by original currency and group totals
- JSON backup and restore
- PWA manifest and service worker for installable/offline app-shell support

## Run locally
This is a static web app. Open the folder with a local static server (recommended) rather than opening `index.html` directly, because service workers require localhost or HTTPS.

For example, with Node installed:
```bash
npx serve .
```
Then open the local URL printed by the command.

## Deploy
Upload the project to a GitHub repository and import that repository into Vercel. Use the following Vercel settings:
- Framework preset: Other
- Build command: leave blank
- Output directory: `.`

## Install on a phone
- Android: open the HTTPS deployment in Chrome and use "Install app" / "Add to Home screen" if offered.
- iPhone: open the HTTPS deployment in Safari, tap Share, then "Add to Home Screen".

## Important limitations
- Data is stored locally in the browser on the current device. There is no login or cloud synchronization in this version. Browser storage can be cleared by the user or operating system; export regular JSON backups.
- Recurring items are templates. Use "Record now" to create a transaction; this version does not run background scheduled payments.
- UPI support launches a UPI intent. PaisaTrack cannot verify payment completion from the return to the app; check the UPI app and update the record manually.
- Native Android/iOS store packages are not included. Capacitor packaging and store submission are future steps.
- Currency conversion rates are not fetched automatically. Amounts remain recorded in their original currencies.

## Privacy
No bank credentials, UPI PINs or OTPs are requested. Never enter those details into PaisaTrack.
