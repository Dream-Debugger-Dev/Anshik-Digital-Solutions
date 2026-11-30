# TRA Group — Project Documentation

This directory is the source of truth for the planned transformation of the existing Anshik Digital Solutions project into the TRA Group digital platform.

## Documentation map

- [Company overview](company/TRA-GROUP-OVERVIEW.md) — purpose, scope, and transformation principles.
- [Current architecture](architecture/CURRENT-STATE.md) — verified baseline of the existing application.
- [Initial security review](security/INITIAL-REVIEW.md) — code-level risks to address before production use.
- [Change log](operations/CHANGELOG.md) — dated record of meaningful project changes.
- [Decision log](decisions/DECISION-LOG.md) — decisions and the reasoning behind them.

## Working rules

1. Preserve the original `main` branch until the TRA Group migration is reviewed and approved.
2. Do all transformation work on `feature/tra-group-foundation` or a clearly named follow-up branch.
3. Record architectural, security, branding, and deployment decisions.
4. Do not publish secrets, private customer information, or production credentials in this repository.
5. Treat security observations as review findings until validated in a controlled test.
6. Prefer incremental, reviewable changes over a large rewrite.

## Status

**Phase 0 — foundation and documentation:** started.

This repository has not yet been renamed, and the production application has not yet been rebranded. The branch is a safe working area for planning and incremental implementation.