<img src="../screenshots/fitvalue-landing.jpg" alt="FitValue landing page with a cost-per-visit calculator">

# FitValue

**Status:** Web MVP · **Live demo:** [ritualgymtracker.netlify.app](https://ritualgymtracker.netlify.app/) · **Platforms:** Web and a native mobile app

FitValue answers one question: is this gym membership still worth what it costs? It tracks visits, works out the cost per visit and shows what a visit is worth. It does not try to be a general fitness tracker.

## Overview

Gym memberships keep costing money whether or not they are used, and the cost is easy to ignore. FitValue makes the cost per visit visible, shows how far the membership is from paying for itself, and suggests whether to keep it, downgrade it or cancel it.

## Architecture

- **Monorepo:** an Expo (React Native) app and a Next.js web app, sharing packages for design tokens, business logic, screens and UI components.
- **Shared logic:** cost-per-visit, unused value and break-even calculations live in one package, so the web and native apps agree.
- **Localisation:** English, German and Turkish, shared across platforms.
- **Quick check-in on iPhone:** a URL (`fitvalue://check-in`) can be triggered from Shortcuts or the Action Button and opens the check-in screen.

## Engineering challenges

- **One calculation, two platforms.** Putting the maths in a shared package means a fix on one platform fixes both. It also means the package must stay free of platform code.
- **Honest numbers.** The app shows the cost per visit as it is. It does not round it down or hide a poor result.

## Technical decisions

- **Narrow scope on purpose.** The README lists what the MVP deliberately leaves out: workout logging, GPS cardio, hydration tracking, coaching and subscription upsells.
- **Guest mode first.** Visits can be logged without an account. Sync to an account is added on top.

## Testing strategy

- **Release gate:** `npm run release:check` runs the full MVP checks.
- **Dependency policy:** a production audit runs against a documented policy.
- **Archive handling:** a dedicated test checks Expo archive extraction with a patched `tar` version.
- **Firebase:** security rules are tested with the Firebase emulator, which needs Java.

## Deployment

The web app is deployed to Netlify (configured in `netlify.toml`). The release-checks workflow installs dependencies, runs the archive test, runs the release gate and runs the production audit policy.

## Completed and planned

**Completed**

- Visit logging with guest mode and account sync
- Membership cost and weekly target setup
- Cost per visit, unused value and break-even guidance
- Consistency views for today, history and settings
- Quick check-in from the iPhone home screen or Action Button
- English, German and Turkish

**Planned or out of scope**

- The README lists workout logging, GPS cardio, hydration, coaching and subscription upsells as deliberately out of scope for this MVP. They are not planned for it.
