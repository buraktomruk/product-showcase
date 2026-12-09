<img src="../screenshots/magnetmiles-board.jpg" alt="MagnetMiles magnet board with sample cities, stats and a next-milestone card">

# MagnetMiles

**Status:** Public web MVP · **Live demo:** [travelfridge.netlify.app](https://travelfridge.netlify.app/) · **Platforms:** Web, with an iOS shell built on Capacitor

MagnetMiles turns the cities you have visited into a fridge board, a world map and a shareable travel recap. Guest mode keeps everything on the device. Optional Google sign-in adds backup and sync.

## Overview

Travel memories are usually spread across photos, notes and map pins. The app gives each visited city a magnet, colours each visited country on a map and stamps a passport, so the collection becomes something you can look at and share.

## Architecture

- **Client:** React 19, Vite 8 and TypeScript 6, built as a static web app.
- **Map:** D3-geo with TopoJSON data at 50 m resolution. The map colours itself as cities are added. There is no third-party map SDK.
- **Export:** board, passport and recap are rendered to PNG with `html-to-image`.
- **Storage:** guest data lives in `localStorage`. The iOS app also mirrors it to Capacitor Preferences so that it can be restored if WKWebView evicts local storage.
- **Accounts (optional):** Firebase Authentication with Firestore for backup and cross-device sync.
- **Native shell:** Capacitor 9, with plugins for the share sheet, saving to Photos, haptics, safe areas and the status bar.

## Engineering challenges

- **Two versions of one collection.** A guest board on one device can diverge from a Google backup. The app detects both versions and asks the user to keep one or to merge them, rather than silently overwriting either.
- **Storage that the OS can evict.** On iOS, web storage can be cleared without warning. The durable mirror in Capacitor Preferences lets the collection recover.
- **A usable map without a heavy dependency.** Country shapes are drawn from vector data, and clicking a country opens its capitals.

## Technical decisions

- **Local-first by default.** An account is never required, and sync is an opt-in.
- **Static deployment.** Nothing needs a server for the core experience.
- **Bundled catalogue.** The city list ships with the app, so the core experience does not depend on a live data service.

## Testing strategy

- **Unit and component tests:** Vitest with JSDOM and React Testing Library. They cover security boundaries, responsive layouts, storage resilience and the onboarding flow.
- **End-to-end tests:** Playwright.
- **Security rules:** Firebase rules are tested against the Firestore emulator.
- **iOS:** a CI workflow compiles the simulator app, launches a populated guest board at the default and at a large text size, and records simulator screenshots as build artefacts.

## Deployment

The web app is deployed to Netlify (configured in `netlify.toml`). A CI workflow builds the iOS simulator app and checks that the native dependency lock is reproducible. Another job checks that the credits file is current.

## Completed and planned

**Completed**

- Virtual fridge board with drag-and-drop arrangement
- Catalogue of the 195 UN-recognised capitals and a curated set of further cities
- Custom cities with a name and a country
- Interactive world map with country details
- Passport stamps and PNG export of the board, passport and recap
- Guest mode, optional Google sign-in and sync
- Native iOS shell with the share sheet and a storage mirror

**Planned or not in the default experience**

- A Premium tier is shown in the app as "coming soon". Its planned features are unlimited city magnets, custom titles and notes, and more city styles.
