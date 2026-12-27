# Zenova Fresh

**Instant essentials, absolute freshness.**

Official quick-commerce storefront and admin inventory system for **KRISHNYANSH ZENOVA PEAKS LTD (RC-9810296)**, powered by Firebase, Paystack and Flutterwave.

Live site: https://fresh.krishnyanshzenovapeaks.com

## Files

- `index.html`: storefront, checkout, order tracking and admin panel
- `privacy.html`: privacy, returns and account deletion
- `manifest.json` and `sw.js`: installable app and offline page
- `logo.png` and `logo-512.png`: app icons
- `.well-known/assetlinks.json`: links the Android app to the site

## Before releasing changes

- Test as a guest, a customer and an admin.
- Raise the cache name in `sw.js` when cached files change.
- Admin access is enforced by the Firestore rules. Keep their admin emails in step with `index.html`.
- Online payments are not yet verified by a server. Check the Paystack or Flutterwave dashboard before dispatch.
- Never commit secret keys or service account files.
