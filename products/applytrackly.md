<img src="../assets/applytrackly-card.svg" alt="ApplyTrackly card. Illustration only, not a screenshot.">

# ApplyTrackly

**Status:** Not yet in the Chrome Web Store · **Live demo:** None · **Platforms:** Chrome extension

ApplyTrackly is a local-first Chrome extension for saving job postings and tracking applications. It has no account, no server and no telemetry. Everything stays in the browser.

This is an illustration, not a screenshot. The product has no public demo.

## Overview

Job searches are spread across browser tabs, spreadsheets and exports from other tools. ApplyTrackly captures a job from the page it is open on, puts it on a board and keeps the history of each application.

## Architecture

- **Capture:** the extension reads the job posting from the open page and offers a review step before anything is saved.
- **Board:** a Kanban dashboard with stages from wishlist to offer, plus separate columns for each kind of closed application. Each closed card shows where the application ended.
- **Storage:** IndexedDB, accessed through Dexie. Each save is a single transaction.
- **Backups:** a JSON export is the canonical backup. HTML and CSV exports are secondary snapshots.
- **Optional on-device review:** where Chrome's built-in Prompt API is available, the extension can select the relevant excerpts of a posting. A keyword review always works, including offline.

## Engineering challenges

- **Imports without duplicates.** An import from another tracker is previewed first. Running it again does not create duplicate applications.
- **Undo for imports.** An import can be undone.
- **A data name that survived a rename.** The product was previously called JobHunter. Internal storage names were kept, so earlier data and backups still load.

## Technical decisions

- **No server by design.** Keeping the data in the browser removes the need for accounts, hosting and privacy agreements for stored job data.
- **The keyword review is the default.** The on-device AI review is an optional extra, so the product works on any Chrome setup.
- **Canonical JSON backup.** One format is the source of truth. Other exports are derived from it.

## Testing strategy

CI runs the following on each change:

- Type checking and linting
- Unit tests, including a check of the public package policy and deterministic ZIP output
- Builds for the public extension and for a stable-identity build
- An upgrade test from the previous release
- End-to-end tests in a real browser
- Accessibility checks with axe-core

## Deployment

Build scripts package the extension in CI. This case study does not claim a public store listing.

## Completed and planned

**Completed**

- Capture of job postings with a review step
- Kanban board with custom columns and smart views
- Application drawer with a progress checklist, dates, notes and the saved description
- Import preview, duplicate-safe re-import and undo
- JSON, CSV and HTML exports

**Planned**

- The README does not list planned features for the public build.
