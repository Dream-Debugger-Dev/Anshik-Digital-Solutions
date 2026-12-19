# AI Agency Operating System — Final Architecture & Implementation Roadmap

**Repository:** Dream-Debugger-Dev/Anshik-Digital-Solutions  
**Target branch:** feature/service-catalogue-delivery-models  
**Product identity:** Anshik Digital Solutions AI Agency Team  
**Client channels:** Website + WhatsApp  
**Autonomy policy:** AI handles discovery, analysis, recommendations and draft proposals; owner approval required for commercial commitments and spending.  
**Status:** Architecture baseline; implementation not yet started.

## 1. Product vision

Build an AI-powered digital agency operating system (AI Agency OS) that handles the initial client journey end-to-end:

1. Receive an enquiry on the website or WhatsApp.
2. Understand the client's business and desired outcome through natural conversation.
3. Discover functional and non-functional requirements.
4. Recommend an appropriately sized solution and explain the technology choices.
5. Explain domain, hosting, ownership and ongoing operating-cost options.
6. Prepare a transparent estimate and a structured proposal using the approved service catalogue.
7. Submit the proposal for owner approval.
8. After owner approval, send it to the client and capture acceptance.
9. Create a structured project record and hand over to delivery operations.

The AI is an agency representative, not a human impersonator. It must identify itself as the Anshik Digital Solutions AI Agency Team when appropriate and offer human escalation.

## 2. Core architectural decision

Use a **single central conversation and orchestration backend** with specialist capabilities, not multiple independent agents with separate databases or conflicting memories.

Website chat and WhatsApp are channel adapters. Both call the same conversation, policy, requirement, pricing and proposal services. This ensures one source of truth and consistent client experience.

### Logical architecture

```text
CLIENTS
  |---------------------------|
  |                           |
Website Chat              WhatsApp Business
  |                           |
  +-------------+-------------+
                |
         Channel Adapters
                |
       FastAPI API Gateway
                |
       Conversation Service
                |
       AI Orchestrator
       |       |        |
       |       |        +-- Policy / Approval Guard
       |       +----------- Business Rules & Catalogue
       +------------------- Specialist Capabilities
                |
     +----------+-----------+-------------+
     |          |           |             |
 Discovery  Requirements  Architecture  Proposal
     |          |           |             |
     +----------+-----------+-------------+
                |
        Pricing / Estimation
                |
        Domain & Hosting Advisor
                |
        Approval Workflow
                |
       Approved Client Proposal
                |
        Project / CRM Records
                |
       Firebase + Admin Console
```

## 3. Recommended technology stack

### Existing frontend
- Keep the current HTML, CSS and vanilla JavaScript site during the first implementation phase.
- Add a responsive website chat interface as a separate component.
- Keep existing lead form, WhatsApp links, feedback page and admin panel working.
- Do not migrate to React/Next.js solely to add chat.

### Backend
- Python 3.12+ (confirm supported runtime at implementation time).
- FastAPI for APIs, webhook endpoints and orchestration.
- Pydantic models for structured request/response validation.
- Async provider adapters for the selected AI model.
- Background task/queue mechanism only when real asynchronous workloads require it; avoid premature infrastructure.

### Data and identity
- Firebase Authentication for owner/admin identity and any future client portal.
- Cloud Firestore for conversations, requirements, proposals, approvals and project records.
- Firebase Storage for approved proposal files and client-provided assets, with access controls.
- Firestore security rules and backend authorization must enforce tenant/client separation.
- Backend service credentials remain server-side and must never be committed to Git.

### AI provider
- Implement a provider-neutral interface so the model can be changed without rewriting business workflows.
- Keep model, token and cost configuration server-side.
- Require structured outputs for requirement summaries, architecture recommendations and proposal drafts.
- Validate model output against Pydantic schemas and business rules before persistence or display.
- Do not let model-generated text directly set prices, approve quotes, purchase services or execute privileged operations.

### Messaging
- Website chat first, using the common conversation API.
- WhatsApp integration through the official WhatsApp Business Platform or an approved provider.
- Store channel identifiers and message delivery status, not credentials in Firestore.
- Handle webhook verification, signature validation where supported, idempotency, retries, rate limits and opt-in/template requirements.
- WhatsApp messages must continue the same client conversation where identity is reliably matched; otherwise ask the client to verify/link the enquiry.

### Document generation
- Generate proposal PDF from validated proposal data, not raw model text.
- Store a versioned proposal record and generated artifact.
- Include scope, exclusions, fees, tax treatment, third-party costs, hosting model, assumptions, timeline, payment milestones and approval status.

## 4. Specialist capability contracts

These are logical modules in the same backend/orchestrator. They do not need separate autonomous agents or separate model calls for every message.

### 4.1 Business Consultant
Discover business name/category, services, target audience, service locations, current digital presence, business objective, main problem, budget band, urgency and decision-maker.

### 4.2 Requirement Analyst
Produce a structured project brief:
- problem statement and desired outcomes;
- user types and roles;
- pages/screens;
- functional requirements;
- non-functional requirements;
- data and workflow needs;
- integrations;
- content/assets available;
- dependencies and assumptions;
- acceptance criteria;
- unresolved questions;
- explicit exclusions.

Ask one or a small number of relevant questions at a time. Do not repeatedly ask for information already captured.

### 4.3 Solution Architect
Map the validated requirements to the simplest suitable solution:
- static landing/business website;
- advanced informational website;
- full-stack application;
- mobile application MVP;
- separate marketing/SEO/branding engagement.

Provide stack recommendations with reasons, alternatives, trade-offs, hosting implications and expected recurring dependencies. Clearly distinguish an advanced static website from a full-stack application. Flag requirements that require human technical review.

### 4.4 Pricing and Estimation
Read the canonical approved service catalogue and pricing rules from backend-managed configuration. Calculate deterministic estimates from service tier, scope units, complexity modifiers and approved add-ons.

Do not let the model invent a price or discount. If scope exceeds a package, mark it custom and require owner review. Store line items, assumptions, exclusions, currency, tax status, catalogue version and estimate validity.

### 4.5 Domain and Hosting Advisor
Explain both delivery models:

**A — Client-owned infrastructure**
- Client owns domain and hosting/cloud accounts and pays providers directly.
- Developer receives delegated least-privilege access.
- Developer configures and deploys only within the agreed scope.
- Client is responsible for renewals and routine operations unless separately contracted.

**B — Developer-managed hosting**
- Developer manages only the agreed operational tasks.
- Domain should remain client-owned wherever possible.
- Hosting, cloud, database, storage, email and API usage charges are itemized and approved.
- A recurring management fee is separate from development fees.
- Monitoring, backups, restore, support hours, response targets, renewals and exit/transfer are explicitly scoped.

The advisor may explain providers and help compare options, but must not claim current availability or prices without a live verified lookup. It must not register domains, create paid accounts, accept terms or purchase hosting without explicit client and owner authorization.

### 4.6 Proposal Generator
Build proposals from validated requirement and pricing objects. Show:
- client/business details;
- project objective and recommended solution;
- stack and architecture summary;
- deliverables;
- inclusions and exclusions;
- client dependencies;
- hosting model and account ownership;
- one-time fees and recurring costs separately;
- third-party charges and tax treatment;
- timeline and assumptions;
- payment milestones;
- revision and warranty terms;
- maintenance options;
- acceptance and expiry.

### 4.7 Client Relationship capability
Send only policy-approved messages: enquiry acknowledgement, missing-information request, proposal-ready notification after approval, approval status, and agreed follow-up. Respect channel consent and opt-out. Escalate complaints, sensitive data, scope disputes, security incidents and unusual requests to the owner.

## 5. Conversation state machine

Use explicit persisted states so the system can resume across channels and sessions.

```text
NEW
  -> DISCOVERY
  -> REQUIREMENTS_IN_PROGRESS
  -> REQUIREMENTS_READY
  -> ARCHITECTURE_DRAFT
  -> ESTIMATE_DRAFT
  -> PROPOSAL_DRAFT
  -> PENDING_OWNER_APPROVAL
  -> APPROVED_TO_SEND
  -> SENT_TO_CLIENT
  -> CLIENT_ACCEPTED | CLIENT_DECLINED | REVISION_REQUESTED
  -> PROJECT_HANDOFF
```

Additional terminal/exception states:
- NEEDS_HUMAN_REVIEW
- ON_HOLD
- CLOSED
- SPAM
- WITHDRAWN

State transitions must be validated server-side. The model can suggest a transition but cannot bypass policy. Keep a timestamped audit event for every important transition.

## 6. Approval and autonomy policy

### AI may do automatically
- Acknowledge new enquiries.
- Ask discovery questions.
- Summarize client requirements.
- Recommend service categories and technology.
- Explain hosting models and likely cost components.
- Prepare draft estimates within approved rules.
- Generate draft proposals.
- Save conversation and project records.
- Notify the owner that a review is needed.

### Owner approval required
- Sending a binding/final quotation or exceptional pricing.
- Discounts, refunds or commercial exceptions.
- Signing/accepting contracts or terms on behalf of the company.
- Domain/hosting purchases, subscriptions and any infrastructure spend.
- Paid advertising spend or third-party purchases.
- Final commitment to delivery dates outside approved standard ranges.
- Unusual security, privacy, legal or technical commitments.
- Production deployments or privileged account/security changes.

An approval record must capture approver, timestamp, exact proposal/version, decision and optional note. Editing a proposal after approval invalidates the approval and requires re-approval.

## 7. Data model (initial Firestore collections)

Use server-generated IDs and tenant/client ownership fields. Proposed collections:

- `clients/{clientId}`: business profile, verified contact references, consent and owner.
- `conversations/{conversationId}`: clientId, channel, channelThreadId, state, assigned owner, timestamps.
- `conversations/{conversationId}/messages/{messageId}`: direction, channel, content, safe metadata, delivery state, timestamp.
- `requirements/{requirementId}`: clientId, conversationId, structured brief, completeness, unresolved questions, version.
- `architecture_recommendations/{recommendationId}`: requirementId, recommended stack, rationale, alternatives, risks, human-review flag.
- `estimates/{estimateId}`: requirementId, catalogueVersion, line items, totals, recurring costs, assumptions, status.
- `proposals/{proposalId}`: estimateId, version, document reference, status, approval record.
- `projects/{projectId}`: accepted scope, clientId, delivery model, milestones, owner and status.
- `infrastructure_records/{recordId}`: projectId, provider, service type, account owner, billing party, renewal date, operational responsibility; never store passwords or secret keys.
- `approval_requests/{approvalId}`: action type, exact payload/version, requester, status, approver and audit timestamps.
- `audit_events/{eventId}`: actor, action, entity, timestamp and safe change summary.

Do not create all collections in one unreviewed migration. Validate Firestore document sizes, indexes, security rules and retention needs before production use.

## 8. Security, privacy and reliability

- Verify Firebase ID tokens in FastAPI for protected routes.
- Use server-side authorization for every client/project resource.
- Enforce least privilege and separate owner/admin/client roles.
- Never expose AI provider keys, WhatsApp tokens, service-account keys or SMTP credentials in frontend files or Git.
- Do not ask clients for passwords, OTPs, payment-card details or recovery codes.
- Sanitize and validate user uploads; restrict file types, sizes and access.
- Treat all client messages and uploaded content as untrusted input, not system instructions.
- Protect against prompt injection and cross-client data leakage.
- Redact secrets and sensitive personal information from logs.
- Add rate limiting, abuse/spam controls, webhook verification and idempotency.
- Provide retention/deletion processes and clear consent/notice for WhatsApp and AI processing.
- Add human escalation for legal, medical, financial, safety, security and high-impact advice.
- Back up data and test restoration before promising backup services.

## 9. Repository-specific implementation boundaries

Current repository baseline:
- Public site: `index.html`, `css/styles.css`, `js/app.js`.
- Admin panel: `admin/admin.html`, `admin/admin.css`, `admin/admin.js`.
- Firebase config and rules: `firebase/firebase-config.js`, `firebase/firestore.rules`.
- Existing lead capture, dynamic services, FAQ, feedback and admin/PWA functionality.

Implementation rules:
1. Preserve the existing static site and admin functions.
2. Do not expose a new backend URL or secrets as hard-coded production assumptions; use environment configuration.
3. Keep AI orchestration on the backend.
4. Do not make the browser call the model provider directly.
5. Do not silently overwrite existing Firestore `siteContent/services` or FAQ documents.
6. Keep the existing service catalogue separate from project-specific estimates.
7. Keep the current main branch untouched; work on `feature/service-catalogue-delivery-models`.
8. Do not merge or deploy production without owner approval.
9. Add a clear development setup guide and example environment file containing placeholders only.

Suggested future structure (adapt to existing repo rather than forcing a restructure):

```text
/
  index.html
  css/
  js/
    app.js
    ai-chat/
  admin/
  firebase/
  backend/
    app/
      main.py
      api/
      core/
      schemas/
      services/
        ai/
        conversations/
        discovery/
        requirements/
        architecture/
        pricing/
        hosting/
        proposals/
        approvals/
        messaging/
      repositories/
    tests/
    requirements.txt
    .env.example
    README.md
  docs/
    ai-agency/
      ARCHITECTURE.md
      DATA-MODEL.md
      SECURITY-AND-PRIVACY.md
      APPROVAL-POLICY.md
      IMPLEMENTATION-ROADMAP.md
```

## 10. Phased implementation plan

### Phase 0 — Repository and security baseline
- Inspect all current code, Firebase rules, admin flows and deployment setup.
- Identify exposed credentials, unsafe writes and existing data assumptions.
- Document current routes, Firestore collections and service rendering.
- Define local development and backend deployment options.
- No production data writes.

**Exit criteria:** baseline report, threat/risk list and confirmed integration plan.

### Phase 1 — Website AI consultation MVP
- Build a chat UI integrated with FastAPI.
- Add conversation creation/resume and message persistence.
- Implement AI provider adapter and safe system instructions.
- Identify the assistant clearly as the agency AI.
- Capture a lead and allow human handoff.
- Initially do not generate final prices or proposals.

**Exit criteria:** a test client can complete a discovery conversation and an owner can review it.

### Phase 2 — Requirement engine
- Add structured discovery schema and completeness checks.
- Generate editable requirement briefs.
- Add clarification loop and versioning.
- Add owner review for incomplete or ambiguous briefs.

**Exit criteria:** validated requirement brief with assumptions and unresolved questions.

### Phase 3 — Architecture recommendation
- Add rules for service classification and stack recommendations.
- Generate rationale, alternatives, risks and infrastructure dependencies.
- Flag complex/high-risk projects for technical review.

**Exit criteria:** repeatable recommendations for representative static, advanced and full-stack test cases.

### Phase 4 — Pricing and estimate engine
- Convert the approved catalogue into versioned backend configuration.
- Implement deterministic line-item calculations.
- Separate one-time, monthly and usage-based costs.
- Add estimate validity and owner approval.
- Keep all draft pricing unpublished until owner approves the rate card.

**Exit criteria:** calculations match approved test cases; model cannot invent prices or discounts.

### Phase 5 — Domain and hosting advisor
- Add the Model A / Model B decision flow.
- Explain ownership, provider billing, operational responsibilities, renewal, backup, support and transfer.
- Add optional verified provider/price lookup later, with source and timestamp.
- No domain purchases or hosting subscriptions.

**Exit criteria:** client can understand and select a delivery model; all recurring charges are separately identified.

### Phase 6 — Proposal and owner approval
- Generate proposal data and PDF.
- Add admin review, edit, approve/reject and versioning.
- Send only after approval.
- Capture client acceptance separately from owner approval.

**Exit criteria:** full proposal lifecycle is auditable and no unapproved proposal can be sent as final.

### Phase 7 — WhatsApp channel
- Integrate official WhatsApp Business Platform/approved provider.
- Add webhook verification, consent, opt-out and message delivery tracking.
- Link verified WhatsApp conversations to existing client records.
- Reuse the same conversation state and orchestration services as website chat.

**Exit criteria:** conversation can move between website and WhatsApp without duplicate records or context loss, where identity is verified.

### Phase 8 — Operational automation
- Project handoff and task creation.
- Renewal reminders and client follow-ups.
- Admin dashboard reporting.
- Monitoring, costs, quality metrics and operational alerts.

**Exit criteria:** owner can oversee all active enquiries and approved projects from the admin console.

## 11. MVP success metrics

Measure:
- Enquiry-to-discovery completion rate.
- Percentage of briefs complete without human clarification.
- Owner correction rate on AI-generated requirements.
- Estimate accuracy against owner-approved quotes.
- Proposal approval/revision rate.
- Client response and abandonment rates.
- AI cost per completed enquiry.
- Human escalation rate.
- WhatsApp delivery/opt-out/error rate.
- Data access and security test results.

Do not optimize only for conversation length or number of automated messages. Optimize for accurate requirements, honest expectations and qualified projects.

## 12. Immediate next steps

1. Review this architecture document and the service catalogue with the owner.
2. Audit current repository and Firebase rules before coding.
3. Produce a Phase 0 report and exact implementation plan.
4. Implement Phase 1 only after Phase 0 is reviewed.
5. Keep every change on the feature branch and provide tests and a change summary.
6. Request explicit owner approval before production Firestore migration, publishing new prices, enabling WhatsApp messaging, or incurring provider costs.

**Suggested commit:** `docs(ai-agency): finalize AI Agency OS architecture and roadmap`
