# My Livestock Friend — Android-ready starter app

This is a bilingual Marathi/English, mobile-first Progressive Web App (PWA) starter.

## Included working features
- Marathi / English language toggle
- Add and remove cows, buffaloes, goats and sheep
- Save vaccination, medicine and check-up records
- Add and remove dated reminders
- Save veterinary contact details with tap-to-call links
- Farmer profile
- Feed guidance cards and introductory government-scheme information
- Export app data as JSON
- Local device storage and basic offline caching

## Run locally
Open `index.html` in a modern browser. For PWA installation/offline service-worker support, serve this folder over HTTPS or localhost.

## Install on Android
1. Host the folder on an HTTPS web host.
2. Open the hosted address in Chrome on Android.
3. Use Chrome menu → Install app / Add to Home screen.

## Important limitations of this starter
- This is a functional first prototype, not a signed APK or Play Store release.
- Data is stored only in the current browser/device. There is no cloud account, multi-device sync, admin dashboard, or server backup.
- Login/registration screens, SMS/push notifications, verified nearby-vet discovery, live market prices, and live government application integrations are not implemented.
- Scheme and feed content is introductory. Verify official information and consult a veterinarian for animal-specific advice.
- Before public release, add secure authentication, backend database, consent/privacy policy, data backup, testing, and Android packaging.

## Suggested production next steps
1. Confirm app owner/developer details and branding.
2. Add secure phone OTP authentication and cloud database.
3. Add server-scheduled notifications.
4. Integrate verified veterinary contacts and official scheme data.
5. Package as Android APK/AAB, test on devices, and prepare Play Store listing.
