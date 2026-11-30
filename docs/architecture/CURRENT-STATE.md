# Existing Application — Current-State Architecture

> Baseline notes from the initial repository code review. Re-check these details against the live Firebase project and deployment configuration before making production changes.

## Repository baseline

- Repository: `Dream-Debugger-Dev/Anshik-Digital-Solutions`
- Default branch: `main`
- Working branch for TRA Group foundation: `feature/tra-group-foundation`
- Existing application style: static HTML, CSS, and browser JavaScript.

## Components observed in the repository

| Area | Existing implementation |
|---|---|
| Public site | HTML, CSS, and JavaScript pages |
| Data | Firebase Firestore |
| Authentication | Firebase Authentication in the admin flow |
| Email | EmailJS integration |
| Admin experience | Browser-based admin dashboard |
| Installability | Admin PWA manifest and service worker |
| Feedback | A feedback page exists; confirm its collection and rules before relying on writes |

## Current architectural shape

The public-facing site and admin interface are browser applications. They communicate with Firebase services directly from client-side JavaScript. This keeps hosting simple, but it makes correct Firebase Security Rules and server-side validation especially important.

## Important verification items

- Confirm the exact Firebase project used by each environment.
- Confirm the deployed hosting target and domain.
- Confirm Firestore collection names and actual production data model.
- Confirm the admin user/role model.
- Confirm whether feedback submission is enabled by the current rules.
- Confirm service-worker cache behavior during releases.
- Confirm no private service credentials are shipped to the browser.

## Evolution approach

Keep the current stack for the foundation phase. Consider a framework or backend migration only when there is a documented need such as server-only secrets, complex workflows, stronger validation, or maintainability limits. Any migration must include a data plan, rollback plan, and acceptance tests.