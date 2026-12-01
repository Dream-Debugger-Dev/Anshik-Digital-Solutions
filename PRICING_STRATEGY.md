# Anshik Digital Solutions — Pricing Strategy & Service Catalogue

**Status:** Proposed launch rate card — pending owner approval and implementation  
**Effective date:** 1 December 2026  
**Currency:** INR (₹)  
**Market:** India, initially local businesses and SMEs in Hyderabad  
**Pricing model:** Fixed one-time project fees unless explicitly marked monthly  
**Tax and third-party costs:** Prices exclude applicable GST, domain, hosting, paid themes/plugins, stock assets, SMS/WhatsApp/API usage, and other third-party charges. These must be disclosed separately in every quotation.

## 1. Approved catalogue target (recommended)

| Service | Recommended price | Billing | Public positioning |
|---|---:|---|---|
| Google Business Profile Setup & Optimization | ₹4,999 | One-time | Core service |
| Business Website (up to 5 pages) | ₹14,999 | One-time | Core service |
| Complete Digital Launch (Google Business Profile + up to 5-page website + basic on-page SEO) | ₹17,999 | One-time | **Most Popular** |
| Website + Custom Admin Panel (scope-based) | Starting at ₹34,999 | One-time | Enquiry / custom quote |
| Business Mobile App (MVP) | Starting at ₹59,999 | One-time | Enquiry / custom quote |
| Local SEO & Google Profile Management | Starting at ₹7,999 | Monthly | Recurring service |
| Website Care & Maintenance | Starting at ₹1,999 | Monthly | Recurring add-on |

The three existing public service cards should initially show the first three core services. The other services can be presented in a clearly labelled “Advanced & Ongoing Services” section only after the owner confirms delivery capacity and service scope. Do not present “Coming Soon” services as currently purchasable.

## 2. Scope boundaries for advertised prices

### Google Business Profile Setup & Optimization — ₹4,999 one-time
Includes:
- Initial business information review and profile setup/claim assistance.
- Business category, service area, hours, contact details and business description configuration.
- Up to 10 supplied business photos uploaded/organized where available.
- Basic profile optimization checklist and handover guidance.
- One revision round.

Excludes:
- Google verification approval or ranking guarantees.
- Review generation, fake reviews, paid ads, ongoing posting, multi-location setup and suspension reinstatement.
- Any third-party photography or content production.

**Important:** Google controls verification and publication. Never promise a guaranteed verification date or a specific Google ranking.

### Business Website — ₹14,999 one-time
Includes:
- Responsive business website up to 5 standard pages.
- Mobile-first layout using an agreed template/customized design.
- Contact form or WhatsApp CTA, map/contact details and basic technical/on-page SEO.
- Basic analytics/Search Console setup assistance where access is provided.
- One round of consolidated revisions.
- 30 days of post-launch bug-fix support.

Excludes:
- Domain, hosting, mailbox, paid plugins, premium stock assets and third-party subscriptions.
- E-commerce, customer login, booking engine, payment gateway, custom CMS/admin panel, multilingual content, copywriting beyond supplied basic content, and ongoing SEO.
- New features or scope changes after approval.

### Complete Digital Launch — ₹17,999 one-time
Includes:
- Everything in Google Business Profile Setup & Optimization.
- Everything in Business Website up to 5 pages.
- Basic on-page SEO for agreed pages.
- Consistent business contact details and WhatsApp lead path.
- One consolidated revision round and 30 days of post-launch bug-fix support.

This is a bundled offer. The sum of the two standalone services is ₹19,998, so the bundle saves ₹1,999. Do not imply that Google guarantees rankings, leads or verification.

### Website + Custom Admin Panel — from ₹34,999
Starting price only. Final quotation follows a written scope covering pages, roles, data model, admin workflows, integrations, security rules, hosting and support. E-commerce, payment processing, complex workflows and third-party subscriptions are quoted separately.

### Business Mobile App — from ₹59,999
Starting price only for a tightly scoped MVP. Final quotation depends on platforms, screens, authentication, backend, push notifications, integrations, publishing and maintenance. Store developer accounts and third-party services are excluded.

### Local SEO & Google Profile Management — from ₹7,999/month
A recurring service, not a one-time setup. The monthly scope must state the number of locations, posts, keyword themes, reporting, on-page work and content deliverables. No guaranteed ranking promises.

### Website Care & Maintenance — from ₹1,999/month
A recurring service with a written monthly allowance for backups/health checks, minor content edits and basic technical checks. New pages, feature development, emergency recovery and third-party charges are excluded unless agreed.

## 3. Optional add-ons (quote separately)
- Additional standard website page: from ₹1,499/page.
- Additional revision rounds or major design changes: estimate before work begins.
- Additional Google Business Profile location: custom quote.
- Copywriting, photography, logo/brand identity, paid ads, e-commerce, booking, payment gateway, CRM and automation: custom quote.
- Domain, hosting, email, paid tools and API usage: billed at actual cost or directly to the client.

## 4. Payment and delivery policy
Recommended default terms:
- 50% advance to schedule and begin work.
- 50% before production launch or final handover.
- Work starts after receipt of required content, credentials/access and advance.
- Delivery timelines begin only after all required inputs are received.
- Scope additions require written approval and may change price/timeline.
- Client owns the final approved deliverables after full payment, subject to third-party licences and platform terms.
- Credentials must be transferred securely; never request or store client passwords in plain text.
- GST, if applicable, is shown separately on the quotation/invoice.

## 5. Pricing change register

| Service / field | Previous public/default price | Recommended new price | Change |
|---|---:|---:|---:|
| Google Business Setup | ₹2,999 | ₹4,999 | +₹2,000 |
| Website Development | ₹4,999 | ₹14,999 | +₹10,000 |
| Complete Business Setup | ₹6,999 | ₹17,999 | +₹11,000 |
| Full Stack Website + Admin Panel | Coming Soon | From ₹34,999 | New starting price |
| Mobile App for Business | Coming Soon | From ₹59,999 | New starting price |
| Local SEO & Google Profile Management | Not listed | From ₹7,999/month | New recurring service |
| Website Care & Maintenance | Not listed | From ₹1,999/month | New recurring add-on |
| Starting-price counter | ₹2,999 | ₹4,999 | Update with core entry price |

**Historical note:** The previous three prices were found in the static service cards in `index.html` and in the Admin Panel's Firestore fallback array in `admin/admin.js`. The previous FAQ also repeated those amounts. Firestore may already contain live administrator-saved values; those values must be inspected before any production data is overwritten.

## 6. Website consistency requirements
The following must agree after implementation:
1. Static service-card fallback in `index.html`.
2. Admin Panel fallback service array and displayed defaults in `admin/admin.js`.
3. Firestore `siteContent/services` data after an explicit owner-approved migration.
4. FAQ answer that lists prices.
5. Starting-price trust counter in `index.html`.
6. Admin stats default and saved price field in `admin/admin.js`.
7. SEO description / Open Graph descriptions that currently mention “starting at ₹2,999”.
8. Any proposal, quotation or downloadable price list generated by the website.

Do not hard-code one price in multiple places if the app can use a single canonical service catalogue. Preserve compatibility with existing Firestore documents and admin edits.

## 7. Market positioning and review cadence
This is a launch-stage, value-oriented small-studio rate card—not a claim that these are the only or exact market rates. Published India 2026 guides show wide variation by scope, freelancer experience, custom functionality and agency overhead. Review actual conversion rate, delivery hours, revisions, support burden and project profitability after the first 5 paid projects or 90 days, whichever comes first.

## 8. Owner decisions still required
- Confirm whether the proposed rate card is accepted before publishing.
- Confirm delivery capacity for ongoing SEO and maintenance retainers.
- Confirm exact limits (pages, revisions, photos, posts, response times) before quoting clients.
- Confirm GST registration/tax treatment with an accountant; do not claim GST-inclusive pricing unless verified.
- Confirm actual Firestore production data before updating live prices.

## 9. Reference benchmarks consulted (1 December 2026)
- Rahul Jha, “Website development cost in India (2026 prices),” updated 27 Nov 2026: https://rahuljha.info/guides/website-development-cost-india/
- UniqueDigit, “Local SEO Pricing in India 2026,” updated 30 Nov 2026: https://www.uniquedigit.com/blogs/local-seo-pricing-india/
- OneRoof Ventures, “SEO packages in India: prices, what's included and how long it takes,” updated 26 Oct 2026: https://www.oneroofventures.com/articles/seo-packages-pricing-india
- Vinayak Agarwal, “Website Development Cost in India (2026),” updated 5 Nov 2026: https://buildwithvinayak.com/website-development-cost-india/

These are published pricing guides and vendor/editorial benchmarks, not audited market transaction data. Use them as directional references, not as guaranteed quotes.
