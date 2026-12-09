# ApplyTrackly

**Status:** Private build · **Live demo:** None · **Type:** Job application tracker, Chrome extension

## Problem

Job applications are spread across browser tabs, spreadsheets and import files. Importing from another tracker can create duplicate entries.

## Value proposition

A local-first tracker in Chrome. It previews an import before saving, can re-run an import without creating duplicates, and supports undo.

## Key capabilities

- Import from Huntr with a preview before anything is saved
- Re-running an import does not create duplicates
- Undo for import changes
- Changes are saved in a single IndexedDB transaction
- Data stays in the browser (local-first)

## Technology

Derived from the project's dependency manifest:

React · TypeScript · Dexie (IndexedDB) · dnd-kit · Chrome extension types · Playwright end-to-end tests · axe-core accessibility tests
