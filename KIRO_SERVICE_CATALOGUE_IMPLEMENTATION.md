# Kiro Brief — Service Catalogue, Scope Details & Hosting Delivery Models

**Repository:** Dream-Debugger-Dev/Anshik-Digital-Solutions  
**Branch:** feature/service-catalogue-delivery-models  
**Primary specification:** `SERVICE_CATALOGUE_AND_DELIVERY_MODELS.md`  
**Status:** Implementation brief; owner approval is required before publishing draft prices or migrating production data.

## Goal

Upgrade the Anshik Digital Solutions public website and admin-managed service catalogue so clients can understand, separately for every service:
1. What the service is for.
2. Its price/range and billing frequency.
3. Exactly what is included.
4. Exactly what is not included.
5. What the client must provide.
6. Whether it is a one-time project or monthly retainer.
7. Which hosting/deployment delivery model applies.
8. Which results are not guaranteed.

The site must prevent clients from assuming that website development automatically includes hosting forever, SEO, paid ads, social media management, lead generation or business growth.

## First: inspect, do not rewrite blindly

Read:
- `SERVICE_CATALOGUE_AND_DELIVERY_MODELS.md`
- `PRICING_STRATEGY.md`
- `IMPLEMENTATION.md`
- `README.md`
- `index.html`
- `js/app.js`
- `admin/admin.js`
- `firebase/firestore.rules`

Preserve the current HTML/CSS/Vanilla JS + Firebase architecture unless a concrete requirement proves it insufficient. Preserve existing admin functionality, Firestore schema compatibility, lead capture, feedback, WhatsApp contexts and PWA behavior.

Do not merge or overwrite `main`. Work on this feature branch and report changed files.

## Public website requirements

### A. Service catalogue layout

Create clear service groups:
- Website Development: landing, static business, advanced business, full-stack application.
- Business Visibility: Google Business Profile setup, Local SEO.
- Care & Support: website maintenance.
- Brand & Creative: branding package.

Do not present all services as one undifferentiated list. Each card should show:
- Service name.
- One-sentence purpose.
- Price or “Starting at” range.
- Billing label (one-time / per month).
- 2–4 short scope highlights.
- A clear CTA with service-specific enquiry context.
- A “View scope” control.

Keep detailed inclusions/exclusions readable on mobile. Use accessible accordions or dedicated detail sections with keyboard support and correct aria-expanded/aria-controls behavior. Do not bury material exclusions in tiny print.

### B. Individual service detail content

Use the exact scope boundaries in the catalogue document. Each service needs separate:
- What's included.
- What's not included.
- Client responsibilities / required inputs.
- Delivery and support terms.
- Price and billing type.

Do not invent scope limits or claim that an optional component is automatically included. If a service price is a range or “starting at”, label it clearly and explain that the final quote depends on discovery and written scope.

### C. Two delivery models

For website and full-stack service enquiries, add a clear delivery-model explainer/selector:

**Model A — Client-Owned Infrastructure**
- Client owns/pays for domain and hosting/cloud accounts.
- Developer deploys/configures only as included in quote.
- Client manages renewals and routine infrastructure unless separately contracted.

**Model B — Developer-Managed Hosting**
- Developer manages agreed hosting operations and deployment.
- Domain ownership should remain with client wherever possible.
- Infrastructure/provider/API charges are separately disclosed and approved.
- Managed hosting/operations fee is recurring and separate from build fee.
- Scope must state monitoring, backup, restore, response targets, renewal and exit/transfer duties.
- Never imply unlimited hosting or lifetime free hosting.

The selected model should be included in enquiry data/proposal context if the current form can safely support it. Do not add a complex checkout/payment flow.

### D. Clear separation of growth services

Show an explicit note:
- A website provides an online presence; it does not guarantee leads or sales.
- SEO is a separate recurring service.
- Paid ads and ad spend are separate.
- Social media management is separate.
- Sales follow-up and business operations remain the client's responsibility.
- Google controls profile verification and search ranking.

Do not claim guaranteed leads, rankings, revenue, traffic or verification.

## Admin panel requirements

- Admin should be able to create/edit service title, description, category, displayed price, billing type, status, highlights and CTA context using the existing data model where feasible.
- Add structured scope fields for included items, exclusions, client responsibilities and support notes only if backward compatibility can be maintained.
- Preserve admin-created custom services.
- Validate price values and billing types.
- Ensure save/reload round-trip does not drop new fields.
- Keep draft/unavailable services hidden from public purchase/enquiry cards, or label them “Enquiry only” where owner approves.
- Do not expose admin-only fields or internal costs publicly.

## Data and Firestore safety

- Do not overwrite the live `siteContent/services` document automatically.
- Inspect current Firestore data only through the existing authorized application flow; do not invent credentials or bypass rules.
- Prepare a migration/backup plan if schema changes are needed.
- Preserve custom services and existing owner edits.
- Request explicit owner approval before any production Firestore write or data migration.
- Never weaken Firestore security rules to make the new UI work.
- Do not add secrets or service-account credentials to client-side code.

## Pricing consistency

The new catalogue contains draft ranges:
- Landing website: ₹5,000–₹8,000.
- Static business website: ₹10,000–₹20,000.
- Advanced business website: ₹20,000–₹40,000.
- Full-stack application: starting ₹40,000+.
- Google Business Profile setup: ₹2,000–₹3,500.
- Basic Local SEO: ₹5,000–₹8,000/month.
- Website maintenance: ₹1,000–₹2,500/month.
- Branding package: ₹3,000–₹8,000.

These conflict with earlier proposed fixed prices in `PRICING_STRATEGY.md`. Do not combine the old and new prices, publish both, or silently choose one. Treat this new catalogue as a draft until the owner approves it. After approval, update all public fallbacks, admin defaults, FAQ text, SEO metadata and generated proposal references consistently. Historical documentation can remain with a dated superseded note.

## Existing implementation hotspots

Prior review found:
- `index.html` contains static service cards and SEO/Open Graph pricing copy.
- `js/app.js` loads the `siteContent/services` Firestore document and renders dynamic service cards.
- `admin/admin.js` has a fallback services array, editable pricing and FAQ defaults.
- Admin stats include a starting-price default.
- Existing WhatsApp service contexts should continue working.

Re-verify all of these against the current branch before editing; do not assume the code has not changed.

## QA / acceptance criteria

- [ ] Every service is in the correct category.
- [ ] Every service has its own visible What's Included and Not Included content.
- [ ] Client responsibilities are clear for every service.
- [ ] One-time and monthly billing are visually distinct.
- [ ] Ranges and “Starting at” labels are accurate and not misleading.
- [ ] Advanced static website is clearly distinguished from full-stack application.
- [ ] Hosting Model A and Model B are explained without confusing ownership and management.
- [ ] Hosting/provider/API charges and recurring management fees are disclosed separately.
- [ ] No service implies guaranteed leads, sales, rankings, verification or growth.
- [ ] Service-specific WhatsApp/enquiry CTAs work.
- [ ] Public site remains responsive and accessible.
- [ ] Existing lead form, feedback flow, admin login, service editor and PWA still work.
- [ ] Existing custom Firestore services still render.
- [ ] Fallback mode works when Firestore is unavailable.
- [ ] No live Firestore document is overwritten without explicit owner approval.
- [ ] No secrets are added to the repository.
- [ ] Existing production content and main branch are preserved.

## Deliverables

1. Implemented website and admin changes on this feature branch, if scope is approved.
2. Updated documentation and a list of changed files.
3. Desktop/mobile preview or screenshots.
4. QA report with pass/fail/not-tested for every acceptance item.
5. Firestore migration proposal only; do not execute without approval.

## Suggested commit

`feat(services): add scoped catalogue and hosting delivery models`
