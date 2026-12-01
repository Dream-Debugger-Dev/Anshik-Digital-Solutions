# Kiro Implementation Brief — Professional Pricing Update

**Repository:** `Dream-Debugger-Dev/Anshik-Digital-Solutions`  
**Source of truth:** `PRICING_STRATEGY.md`  
**Status:** Documentation prepared; implementation NOT yet performed  
**Target:** Update the public pricing experience and all fallback/admin/FAQ references without silently overwriting live Firestore data.

## Objective
Implement the owner-approved rate card in `PRICING_STRATEGY.md`. Before changing code, read that document fully and inspect the current branch. Do not invent additional prices or alter service scope.

## Current architecture findings
- `index.html` contains static fallback cards for Google Business Setup (₹2,999), Website Development (₹4,999), Complete Business Setup (₹6,999), and two Coming Soon cards.
- `admin/admin.js` contains a fallback `servicesData` array with the same three prices.
- `admin/admin.js` uses Firestore document `siteContent/services` as the saved service catalogue.
- `js/app.js` loads `siteContent/services` and replaces the first `.services-grid` with dynamic cards.
- `admin/admin.js` default stats use `price: 2999`; `index.html` has a `data-count="2999"` starting-price counter.
- FAQ fallback content in `admin/admin.js` repeats the old prices.
- SEO/Open Graph metadata in `index.html` also refers to “starting at ₹2999”.
- The admin panel exposes editable service prices and stores the list in Firestore.

## Target prices
Use exact prices and billing labels from `PRICING_STRATEGY.md`:
- Google Business Profile Setup & Optimization — ₹4,999 one-time.
- Business Website (up to 5 pages) — ₹14,999 one-time.
- Complete Digital Launch — ₹17,999 one-time; mark Most Popular.
- Website + Custom Admin Panel — from ₹34,999; enquiry/custom quote until fully scoped.
- Business Mobile App — from ₹59,999; enquiry/custom quote until fully scoped.
- Local SEO & Google Profile Management — from ₹7,999/month.
- Website Care & Maintenance — from ₹1,999/month.

Do not put all seven into the original three-card grid without a deliberate, responsive information architecture. Keep the three core one-time packages prominent. Put advanced and recurring services in a separate section or leave them as enquiry-only until their scope is confirmed.

## Required implementation tasks

### A. Establish one canonical catalogue
1. Introduce a single default catalogue/configuration source (for example, a small `js/pricing-config.js` module or an equivalent shared data file) that can be consumed by the public page and admin panel.
2. Avoid maintaining different hard-coded price values in HTML, FAQ, stats and admin fallback arrays.
3. Keep the Firestore schema compatible with the existing `siteContent/services` document and its `list` array.
4. Preserve existing service fields where possible: `icon`, `title`, `desc`, `price`, `context`, `popular`. Add a billing field only if the renderer/admin UI can handle it safely.

### B. Update public catalogue
1. Update the three core card prices and copy to match the pricing strategy.
2. Show “one-time” for one-time services; show “per month” for recurring services. Never label every price one-time.
3. Clearly display scope boundaries (e.g. up to 5 pages) and “starting at” for custom services.
4. Mark Complete Digital Launch as Most Popular.
5. Do not claim guaranteed Google verification, search rankings, leads, revenue or delivery times.
6. Ensure WhatsApp CTAs continue to use the existing contexts and the correct service enquiry message.
7. Add a separate advanced/ongoing services section only if its content and responsive layout are complete.


### B1. Package detail presentation (mandatory)
1. Use `PRICING_STRATEGY.md` sections “Client-facing package scope sheets” and “Universal project rules” as the only source for package inclusions/exclusions.
2. For every purchasable package, expose clearly separated “What's included” and “Not included” details. Use accessible accordions/details panels or dedicated package-detail sections; do not hide material exclusions in tiny text.
3. Show the scope limits near the price: page count, locations, revisions, support duration, monthly caps and billing frequency as applicable.
4. Distinguish fixed-price packages from “Starting at” custom quotes. Do not imply the starting price covers features expressly excluded from the starting scope.
5. For recurring packages, show monthly billing, included monthly allowance, cancellation/term conditions and non-rollover rule.
6. Add a concise universal note covering GST/third-party costs, client-provided content/access, change requests and no-guarantee statements.
7. Ensure the same scope information is available in a print-friendly/downloadable quotation or package details view if the site already supports such output; do not invent an order/payment workflow.
8. Keep the mobile experience readable and keyboard accessible. Accordions must expose expanded/collapsed state to assistive technology.
9. Do not advertise advanced or recurring packages as active until the owner confirms operational capacity and approves the public copy.

### C. Update admin panel
1. Update fallback/default catalogue values to match the canonical catalogue.
2. Make billing type visible/editable if introduced.
3. Validate price inputs as non-negative numeric INR values; do not silently accept arbitrary text.
4. Ensure saving and reloading the catalogue round-trips every field without dropping billing labels or service metadata.
5. Keep admin-created custom services working.
6. Do not change Firebase authentication or security configuration as part of this task.

### D. Firestore migration — SAFETY GATE
1. Do not overwrite Firestore production data automatically on page load.
2. First inspect whether `siteContent/services` exists and capture a backup/export of its current `list`.
3. If it exists, compare it with the new catalogue and prepare a migration plan. Preserve custom services and admin edits unless the owner explicitly approves replacing them.
4. Do not seed production Firestore from client-side code merely because a document is missing, unless the existing app's intended setup process is understood and documented.
5. Ask the owner to approve the exact Firestore write/migration before applying it.

### E. Update all references
Search the entire repository for:
- `2999`, `2,999`, `4,999`, `4999`, `6,999`, `6999`
- old pricing FAQ text
- “starting at” metadata
- any generated quote/price-list templates

Update:
- `index.html` static fallbacks.
- `admin/admin.js` service fallback and stats default.
- FAQ default answer and any saved FAQ content only through an approved migration.
- SEO description and Open Graph metadata.
- Any documentation or pricing display component.

Do not change historical records or unrelated client project prices.

### F. QA checklist
- [ ] Public page shows the correct three core prices.
- [ ] Every advertised package has visible, accurate What's Included / Not Included details.
- [ ] Scope caps (pages, locations, revisions, support, monthly limits) are visible before enquiry.
- [ ] Recurring packages clearly show monthly billing, term/cancellation and non-rollover terms.
- [ ] Custom packages are labelled Starting at and do not imply unscoped features are included.
- [ ] Universal tax, third-party cost, client responsibility and change-request disclosures are present.
- [ ] Prices remain correct when Firestore is unavailable (fallback mode).
- [ ] Prices remain correct when Firestore has the new catalogue.
- [ ] Existing custom services still render.
- [ ] Admin edits save and reload correctly.
- [ ] Billing labels distinguish one-time and monthly services.
- [ ] Starting-price counter displays ₹4,999 (or is removed if misleading).
- [ ] FAQ and SEO metadata contain no stale ₹2,999 / ₹4,999 / ₹6,999 claims.
- [ ] Mobile layout is readable and CTAs work.
- [ ] No “guaranteed ranking”, guaranteed verification or misleading claims are present.
- [ ] No Firestore production write occurred without explicit approval.

## Deliverables
1. Code changes on a dedicated branch.
2. A summary of changed files and key decisions.
3. A Firestore migration/backup plan; do not execute the migration without owner approval.
4. Screenshots or a preview URL for desktop and mobile.
5. A test report showing each QA checklist item as pass/fail/not tested.

## Suggested commit message
`feat(pricing): introduce professional service rate card`

## Important instruction
This document authorizes implementation work in the codebase only after the owner confirms the rate card. It does not authorize destructive changes to Firestore production data. If a requirement conflicts with the current schema, explain the conflict and propose a safe migration rather than silently changing data.
