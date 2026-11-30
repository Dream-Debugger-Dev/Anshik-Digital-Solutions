# TRA Group — Overview

## Purpose

TRA Group is the intended umbrella identity for the next evolution of the existing Anshik Digital Solutions project. The current repository is being used as the starting point so that useful work, history, and existing functionality are not discarded.

## Transformation objective

Evolve the existing website and its supporting admin capabilities into a maintainable digital foundation that can support TRA Group's public presence and future business operations.

## Guiding principles

- **Preserve before changing:** retain the existing application and Git history.
- **Document decisions:** record what changes, why it changes, and how it is verified.
- **Secure by default:** restrict administrative data and writes to authorized roles.
- **Incremental delivery:** ship small, testable improvements.
- **Avoid unnecessary rewrites:** keep the current stack unless a documented requirement justifies a change.
- **Operational clarity:** define ownership, deployment, backups, and incident response before production expansion.

## Initial scope

1. Establish a documented project baseline.
2. Define TRA Group brand and content requirements.
3. Review and harden authentication, authorization, validation, and Firestore rules.
4. Improve the public website and admin experience.
5. Establish repeatable testing, deployment, and operational records.
6. Add business modules only after requirements and access boundaries are agreed.

## Not in scope yet

- Replacing the entire application with a new framework.
- Changing the production domain or DNS.
- Deleting legacy pages, data, or Firebase resources.
- Changing the default branch or repository name.
- Publishing unverified company claims, service details, or contact information.

## Current status

Planning and documentation are underway on `feature/tra-group-foundation`. The existing `main` branch remains the baseline.