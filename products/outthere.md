<img src="../screenshots/outthere-planner.jpg" alt="OutThere planner asking where the day starts, when to leave and the mood">

# OutThere

**Status:** Pre-beta · **Live demo:** [outthereee.netlify.app](https://outthereee.netlify.app/) · **Platforms:** Web, as an installable PWA

OutThere answers one question: where can I go today, do something worthwhile and still be home on time? It starts from a place, a time window and a mood, and recommends places that fit.

## Overview

A map shows distance and a review site shows places. Neither shows whether a place fits into an afternoon. OutThere checks the whole day:

```
outbound + visit + return + safety reserve <= time available
```

The first launch market is Munich. The engine works from any starting point.

## Architecture

- **Frontend:** a Next.js App Router application, installable as a PWA.
- **Recommendation pipeline:** the request is validated and the search radius is derived from the time budget (5 to 120 km). Places are discovered, normalised and de-duplicated. Driving times are fetched from a route matrix in both directions, because routes are not symmetric. The ranking runs in the engine. Opening hours are fetched only for the shortlist, and the list is ranked again.
- **Engine:** `@outthere/engine` is a framework-free TypeScript package. It imports no React, Next or browser APIs, so it runs under plain Node and can be tested on its own.
- **Media:** destination photos come from Wikidata and Wikimedia Commons, and only those photos are cached.
- **Monorepo:** pnpm workspaces, with the engine as a separate package.

## Engineering challenges

- **Time fit with real opening hours.** A place is excluded if listed opening hours leave less than the minimum visit after arrival. A visit can be shortened to fit, but never below its minimum. Nobody is asked to wait for a place to open.
- **Asymmetric routes.** Outbound and return times are measured separately, because the way out and the way back are often different.
- **Privacy in the request path.** Coordinates are sent in POST bodies, never in URLs. Responses are `no-store`. The app keeps no accounts and does not store starting locations.

## Technical decisions

- **An empty answer is an answer.** When nothing fits, the app shows an empty result rather than filling the list.
- **Driving only, for now.** Public transit is not part of the current scope.
- **Consent before analytics.** PostHog analytics in the EU run only after the user agrees. They are off in the production build.
- **A written backlog.** Work outside the MVP is logged in a backlog file and deferred until the previous item has been measured.

## Testing strategy

- **Engine tests:** the engine is framework-free, so its ranking and time-fit logic can be tested without any UI.
- **Component and accessibility tests:** Testing Library, with axe-core for accessibility checks.
- **CI:** the CI workflow includes a production dependency audit (`pnpm audit --prod`).

## Deployment

The web app is deployed to Netlify. The app is pre-beta and is not presented as production-ready.

## Completed and planned

**Completed**

- Starting point, time window and mood as the three inputs
- Driving-time matrix in both directions
- Time-fit ranking with opening hours and a safety reserve
- Saved places and a "hide places I have visited" switch, stored only in the browser
- Destination photos and an installable PWA

**Planned (post-MVP, in priority order)**

1. Weather awareness
2. Shareable plan image
3. SEO pages for places and trip lengths
4. Public transit
5. A second city
6. Affiliate links

The backlog notes that each item should only start once the previous item's metric has been measured.
