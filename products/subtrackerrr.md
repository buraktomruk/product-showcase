<img src="../screenshots/subtracker-landing.jpg" alt="SubTracker landing page with a renewal timeline and an example view">

# SubTracker

**Status:** Private beta · **Live demo:** [subtrackerrr.netlify.app](https://subtrackerrr.netlify.app/) · **Platforms:** Web (installable PWA) and an iOS shell built on Capacitor

SubTracker is a control centre for recurring money: subscriptions, fixed bills, instalments and income. It shows what renews next, what the year will cost and which cancellation deadlines are coming up. It works without connecting a bank account.

## Overview

Subscriptions renew quietly, and their total is hard to see. SubTracker collects them in one place and turns renewal dates into a timeline, with spend insights and reminders.

## Architecture

- **Client:** React 18, Vite, Tailwind CSS, Recharts and the Firebase Web SDK.
- **API:** Express 5, packaged as a Netlify Function. `/api/*` and `/auth/*` are rewritten to it.
- **Data and identity:** Firebase Authentication and Firestore. Guest use runs in an anonymous Firebase workspace, with browser storage as a fallback.
- **Sessions:** on the web, the API uses encrypted same-origin session cookies.
- **Native app:** the same client runs in Capacitor 8, with native Google sign-in. The native app sends the Firebase ID token as a bearer token, because the cookie-based session does not work across origins inside WKWebView.

## Engineering challenges

- **Authentication in a native shell.** Cookies do not travel reliably from WKWebView to a separate API origin. Switching the native app to bearer tokens solved it, and the web keeps the stricter cookie session.
- **Guest data and sign-in.** A guest workspace can be linked directly to a newly signed-in account, or offered as an import. The user decides which one happens.
- **Reading bank exports without uploading them.** CSV files are analysed in the browser. A small text classifier trained on bundled examples separates recurring charges from ordinary purchases and recognises quarterly billing.

## Technical decisions

- **On-device analysis.** The CSV file, the contract text and the classifier stay in the browser. No API key, model download or upload is required.
- **Suggestions with evidence.** A detected cancellation deadline shows the supporting text from the contract and needs confirmation before it is saved.
- **Feature flags for unfinished work.** Email and password sign-in exists behind a disabled flag until production verification is complete.

## Testing strategy

CI runs the following jobs on each change:

- Client tests and build
- Client Playwright tests and migration regression tests
- Server tests
- Firestore security rules against the emulator
- A production dependency audit for each package directory

A separate uptime workflow probes the production site and checks the page, the health endpoint and the readiness endpoint.

## Deployment

The web app and API are deployed to Netlify. The iOS app is built from the same client code with Capacitor.

## Completed and planned

**Completed**

- Tracking for subscriptions, bills, instalments and income
- Monthly and annual projections, upcoming payments and category spend
- CSV import with on-device detection of recurring charges
- Cancellation deadlines found in German and English contract text
- Guest mode, Google sign-in and the installable web app
- Native iOS shell with native authentication

**Planned or not in the default first release**

- Email and password sign-in, behind a disabled flag
- Shared vault APIs
- Monetisation surfaces
- Sign in with Apple

All four are behind feature flags and are not part of the default experience.
