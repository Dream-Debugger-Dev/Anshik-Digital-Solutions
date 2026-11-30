# Decision Log

Record important decisions with date, status, context, and consequences. Add new decisions at the top.

## 2026-11-30 — Use a separate foundation branch

- **Status:** Accepted
- **Decision:** Perform initial TRA Group documentation and transformation work on `feature/tra-group-foundation`, leaving `main` untouched.
- **Context:** The existing repository contains working project history and application functionality that should be preserved.
- **Consequences:** Changes can be reviewed before any merge or production release.

## 2026-11-30 — Preserve the current application stack initially

- **Status:** Accepted for the foundation phase
- **Decision:** Keep the existing HTML/CSS/JavaScript and Firebase architecture while documenting and hardening it.
- **Context:** A rewrite would add risk before requirements, data flows, and production constraints are fully documented.
- **Consequences:** Framework/backend migration proposals must include a clear requirement, migration plan, test plan, and rollback strategy.