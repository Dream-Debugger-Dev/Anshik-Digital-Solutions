# Initial Security Review

> This is a preliminary code-level review, not a penetration test or confirmation of live-system exploitability. Revalidate every item against the deployed Firebase project before changing production rules.

## Priority findings to investigate

### 1. Firestore authorization boundaries — high priority

The reviewed rules appeared to allow any authenticated user to read lead records and to write the `siteContent` area. Authentication alone does not prove that a user is an authorized administrator.

**Required action**
- Define an explicit admin authorization model (for example, trusted custom claims or a tightly controlled role document).
- Restrict lead reads and all administrative writes to authorized admins.
- Keep public website reads limited to explicitly public content.
- Add tests for anonymous, ordinary authenticated, and admin users.

### 2. Client-side input rendering — high priority

The admin code uses HTML string rendering in places. If Firestore content or user-submitted values are inserted without safe escaping, stored or reflected script injection may be possible.

**Required action**
- Treat all database and form content as untrusted.
- Prefer `textContent` and DOM node creation for plain text.
- Sanitize only where rich HTML is intentionally supported, using a maintained sanitizer.
- Validate input on both client and trusted server/rules boundary.

### 3. Feedback collection permissions — verify

A feedback page exists, but the reviewed rules may not permit the expected feedback writes.

**Required action**
- Confirm the collection name and intended public submission flow.
- Add narrowly scoped create-only validation if public submissions are required.
- Prevent public reads, updates, and deletes unless explicitly needed.

### 4. Browser-exposed configuration

Firebase web configuration and EmailJS public identifiers are present in client-side code. Browser configuration values are not equivalent to private server credentials, but abuse protection must rely on security rules, authorized domains, quotas, and provider-side restrictions.

**Required action**
- Never place private API secrets or service-account keys in frontend files.
- Restrict Firebase API usage and authorized domains where supported.
- Review EmailJS template permissions, allowed origins, and rate limits.

### 5. PWA cache and release behavior — medium priority

The admin service worker caches application assets. A stale cache can leave users running old code after a release.

**Required action**
- Use deliberate cache versioning and an update strategy.
- Test install, update, offline fallback, and logout behavior.
- Avoid caching sensitive authenticated responses.

## Release gate

Do not launch the TRA Group admin experience with real customer or lead data until authorization rules, input rendering, and feedback permissions have been verified and tested.

## Review record

- Review type: static/code-level initial review
- Scope: repository files previously inspected
- Live Firebase rules deployment: not independently verified
- Penetration testing: not performed
- Status: findings require validation and remediation