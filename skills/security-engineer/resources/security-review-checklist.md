# Security Review Checklist
## Application Security Standard — Production Web Applications, APIs, Auth, Sessions, Data Access, and Hardening

Use this checklist when reviewing, designing, refactoring, debugging, or hardening the security of a production-grade application.

This checklist is focused on practical product security:
- reduce real risk
- verify trust boundaries
- protect sensitive actions and data
- improve secure engineering quality
- support maintainable mitigations

This is not an offensive testing checklist.
This is a defensive security review checklist for real engineering teams.

The goal is to evaluate:
- trust boundaries
- authentication security
- authorization correctness
- session safety
- input validation
- output safety
- API protection
- data exposure
- secrets hygiene
- logging and error leakage
- deployment and CI/CD hardening
- overall production risk

---

# 1. Understand the System Before Judging Security

Before making recommendations, confirm:

- What does the application do?
- Who are the users?
- What are the sensitive actions?
- What data is private or high impact?
- Where does user input enter?
- Where are the trust boundaries?
- What auth model is used?
- What privileged roles exist?
- What third-party systems are involved?
- What must remain unchanged?

## Review Standard
Security review must be grounded in the actual system and product behavior.

## Red Flags
- giving generic security advice without understanding the app
- focusing on minor hygiene before identifying critical risks
- assuming security boundaries from UI behavior alone
- treating all issues as equal severity

---

# 2. Trust Boundary Mapping

Identify all major trust boundaries:

- browser to server
- authenticated user to privileged action
- normal user to admin-only behavior
- public route to private route
- webhook sender to application
- file upload source to storage and rendering
- application to database
- application to third-party services
- developer environment to production environment

## Review Standard
Every boundary must be explicit and defended appropriately.

## Strong Signals
- clear separation of public and protected behavior
- server-side enforcement of sensitive operations
- minimal trust in client-provided data

## Red Flags
- unclear access boundaries
- hidden UI used as a substitute for access control
- trust assumptions not enforced server-side
- no distinction between public and sensitive endpoints

---

# 3. Authentication Security

Review all authentication-related flows:

- sign up
- sign in
- sign out
- password reset
- email verification
- magic link
- OAuth
- MFA if present
- session issuance and invalidation
- lockout or abuse protections where relevant

Ask:
- Are credentials handled safely?
- Are sensitive auth tokens protected?
- Can auth flows be abused for user enumeration?
- Are auth failures too specific?
- Is password reset scoped and expired correctly?
- Are tokens invalidated after use when necessary?

## Review Standard
Authentication must be resistant to common abuse and must not leak sensitive information.

## Strong Signals
- secure token lifecycle
- minimal auth error leakage
- explicit expiration rules
- abuse resistance on sensitive auth routes
- safe logout and session invalidation

## Red Flags
- account enumeration through precise error messages
- reusable reset artifacts without strong controls
- long-lived unbounded auth tokens
- insecure storage of credentials or tokens
- missing invalidation after password reset or critical account change

---

# 4. Authorization and Access Control

Review whether the system properly limits actions and data access.

Check:
- role-based access
- ownership checks
- tenant isolation
- object-level access control
- admin-only routes
- sensitive mutations
- access to historical, deleted, or archived records
- shared-resource access rules

Ask:
- Can one user access another user’s data?
- Are admin checks enforced server-side?
- Are object ownership checks present per request?
- Are sensitive actions gated at the correct layer?
- Are shared access rules explicit and bounded?

## Review Standard
Authorization must be enforced server-side at the data and action boundaries.

## Strong Signals
- server-side role and ownership checks
- deny-by-default protection for sensitive actions
- scoped data access in queries and mutations

## Red Flags
- UI-only access restriction
- authenticated users treated as universally authorized
- object access based only on client-visible IDs
- weak shared-resource enforcement
- admin protection hidden only in navigation or page guards

---

# 5. Session and Cookie Security

Review session storage and cookie behavior.

Check:
- `httpOnly`
- `secure`
- `sameSite`
- cookie scope and path
- token rotation if applicable
- session expiration
- logout invalidation
- account-switch behavior
- reuse risk

Ask:
- Are session tokens readable by client JavaScript unnecessarily?
- Are cookies properly protected in production?
- Is sameSite policy aligned with app needs?
- Are sessions too long-lived?
- Does logout actually invalidate access?

## Review Standard
Sessions and cookies must protect identity without unnecessary exposure.

## Strong Signals
- httpOnly cookies for session tokens
- secure cookies in production
- deliberate sameSite policy
- explicit session expiration and invalidation

## Red Flags
- sensitive tokens stored in localStorage without strong reason
- insecure cookie configuration
- sessions surviving critical account changes unintentionally
- logout only clearing UI state but not session validity
- weak session lifetime controls

---

# 6. Input Validation at the Server Boundary

Review how the system handles untrusted input.

Input sources include:
- request body
- query params
- route params
- headers
- cookies
- multipart form fields
- file uploads
- webhook payloads
- callback URLs
- search and filter values

Ask:
- Is input validated server-side before use?
- Are allowed values constrained?
- Are types, formats, and lengths validated?
- Are IDs validated before use?
- Are dangerous free-form inputs handled carefully?

## Review Standard
The server must treat all external input as untrusted.

## Strong Signals
- schema validation at request boundaries
- explicit allowed-value checks
- clear validation failures
- safe handling of optional and nullable inputs

## Red Flags
- trusting frontend validation alone
- spreading raw request bodies into DB operations
- using unvalidated redirect URLs
- raw params directly controlling sensitive behavior
- weak validation on admin or mutation routes

---

# 7. Output Safety and Rendering Risks

Review whether untrusted content is rendered safely.

Check:
- HTML rendering
- markdown rendering
- rich text rendering
- user-generated content
- filenames and labels
- reflected values in UI
- redirect destinations
- downloadable content or previews

Ask:
- Could untrusted content execute in the browser?
- Is HTML sanitized where needed?
- Are dangerous rendering paths avoidable?
- Are reflected values escaped correctly?
- Are redirect targets validated?

## Review Standard
Untrusted content must not become executable or privileged behavior.

## Strong Signals
- safe rendering defaults
- sanitization where rich content is allowed
- strict redirect validation
- no unnecessary HTML injection paths

## Red Flags
- unsafe HTML rendering
- unsanitized markdown or rich text
- open redirect behavior
- user-controlled content embedded into privileged contexts
- output contexts not considered carefully

---

# 8. API Security

Review all route handlers, APIs, and server actions.

Check:
- authentication requirements
- authorization checks
- input validation
- response minimization
- rate-sensitive behavior
- id-based resource access
- destructive action confirmation
- webhook verification if present

Ask:
- Is every sensitive endpoint authenticated?
- Is every sensitive operation authorized?
- Can object IDs be tampered with to access other records?
- Are response payloads returning more than needed?
- Are rate-sensitive endpoints protected appropriately?

## Review Standard
APIs must be safe even if the client is malicious.

## Strong Signals
- request auth and ownership checks on every protected route
- minimal response fields
- clear admin-only route protection
- scoped DB queries based on requester identity

## Red Flags
- trusting the client to hide unauthorized options
- public or weakly protected mutation routes
- object-level access control missing
- sensitive endpoints with broad payload exposure
- no consideration for brute force, abuse, or replay-sensitive flows

---

# 9. Database and ORM Access Safety

Review how database operations are scoped and protected.

Check:
- ownership filtering in queries
- role-aware query scoping
- minimal field selection
- safe create/update mapping
- delete protection
- transaction use in critical flows
- raw query usage
- exposure of internal fields

Ask:
- Can a user read another user’s records?
- Can user input write to fields it should not control?
- Are dangerous fields mass-assignable?
- Are transactions used for critical multi-step operations?
- Are sensitive fields returned to frontend unnecessarily?

## Review Standard
Database access must enforce application security assumptions, not undermine them.

## Strong Signals
- user-scoped queries
- explicit payload mapping
- protected mutation paths
- careful exposure of only needed fields

## Red Flags
- full record fetches returned casually
- broad updates with raw request payloads
- mass assignment risk
- raw query usage without strong reason and safeguards
- query scoping handled only in UI logic

---

# 10. Secrets and Configuration Security

Review how secrets and runtime configuration are handled.

Check:
- `.env` separation
- server-only variables
- accidental frontend exposure
- secret logging
- third-party API credentials
- default passwords or keys
- dev/prod configuration separation
- preview environment exposure

Ask:
- Are secrets ever exposed to the frontend bundle?
- Are sensitive values printed in logs?
- Are production secrets used safely?
- Are insecure defaults left enabled?
- Are environment-specific configs separated clearly?

## Review Standard
Secrets must remain server-side, controlled, and minimally exposed.

## Strong Signals
- no secret exposure in public runtime vars
- controlled secret injection in deployment
- safe logging hygiene
- environment-aware configuration

## Red Flags
- secrets stored in public variables
- credentials committed to source control
- debug configuration enabled in production
- secret values echoed in logs or error traces
- production and development credentials mixed carelessly

---

# 11. Frontend Security Boundaries

Review what the frontend knows and what it assumes.

Check:
- client-visible session data
- storage of tokens
- privileged flags in client state
- hidden admin UI
- unsafe third-party scripts
- client-only role enforcement
- excessive sensitive data in props or hydration payloads

Ask:
- Is the client receiving more data than necessary?
- Are tokens stored unsafely?
- Is privileged logic enforced only in UI?
- Are third-party scripts increasing risk?
- Could a user tamper with client-side state to access restricted flows?

## Review Standard
The frontend is not a trusted enforcement layer.

## Strong Signals
- minimal sensitive data in client
- UI convenience separated from server enforcement
- no assumption that hidden means protected

## Red Flags
- admin-only buttons hidden but routes not protected
- role/permission logic only on the client
- tokens accessible to client code unnecessarily
- large sensitive server payloads sent to client without need

---

# 12. File Upload and Media Security

Review all file-handling surfaces.

Check:
- allowed file types
- server-side MIME or extension checks
- size limits
- storage location
- public/private access
- executable content risk
- filename safety
- metadata trust assumptions
- rendering of uploaded content

Ask:
- Can dangerous files be uploaded?
- Is access scoped properly?
- Are filenames sanitized?
- Are user-controlled uploads rendered in risky contexts?
- Are limits enforced server-side?

## Review Standard
Uploads must be tightly validated, safely stored, and carefully exposed.

## Strong Signals
- strict type and size validation
- server-side checks
- safe storage paths
- limited rendering contexts

## Red Flags
- client-side validation only
- executable or active content allowed casually
- public access to private uploads
- trusting user filenames
- missing upload limits

---

# 13. CSRF, XSS, IDOR, and Redirect Risks

Review common web application risk classes carefully.

## CSRF
Check:
- cookie-based authenticated mutations
- CSRF tokens or other strong protections where needed
- sameSite alignment
- unsafe cross-origin mutation surfaces

## XSS
Check:
- HTML injection
- unsafe rendering of user-generated content
- reflected output
- dangerous third-party script patterns

## IDOR / Broken Object-Level Authorization
Check:
- direct object access by ID
- ownership validation per request
- admin bypass assumptions
- access to records across users or tenants

## Open Redirect
Check:
- redirect params
- callback destinations
- login return URLs
- post-action redirect logic

## Review Standard
These risks must be reviewed based on actual data flows and auth model, not box-checking.

## Strong Signals
- request-level ownership checks
- safe redirect allowlists
- no unsafe HTML rendering
- mutation protections aligned with session model

## Red Flags
- raw IDs accepted without ownership checks
- reflected content paths without safe encoding
- redirect target taken directly from user input
- cookie-authenticated mutations without proper protection assumptions

---

# 14. Error Handling and Information Leakage

Review what errors reveal.

Check:
- stack traces in production
- raw database errors
- auth error precision
- internal implementation details
- debug mode leakage
- verbose API errors
- sensitive values in traces

Ask:
- Can users see internal paths, stack traces, or DB details?
- Do auth errors reveal whether an account exists?
- Are sensitive exception details exposed?
- Are production errors mapped safely for users?

## Review Standard
Errors should help operators without leaking internal details to attackers.

## Strong Signals
- safe user-facing errors
- detailed internal logging only where protected
- clear separation of debug and production behavior

## Red Flags
- raw exceptions shown to end users
- detailed database or ORM errors exposed publicly
- auth responses that reveal too much
- stack traces accessible in production

---

# 15. Logging, Auditability, and Sensitive Data Exposure

Review observability from a security perspective.

Check:
- logs for privileged actions
- audit trails for admin changes
- logging of secrets or PII
- failed auth logging
- abuse signal logging
- privacy-aware structured logging

Ask:
- Are sensitive actions auditable?
- Are secrets or tokens appearing in logs?
- Are logs useful for incident response?
- Are personal data fields over-logged?
- Are auth failures monitored appropriately?

## Review Standard
Logs must be useful, safe, and proportionate.

## Strong Signals
- audit logging for admin or destructive actions
- no secret leakage
- security-relevant failure visibility
- privacy-conscious logging discipline

## Red Flags
- secrets or tokens in logs
- no auditability for privileged operations
- over-logging of personal data
- operational blindness for suspicious behavior

---

# 16. Abuse Resistance and Rate-Sensitive Flows

Review routes and features that can be abused operationally.

Check:
- login attempts
- password reset requests
- signup flows
- OTP/magic link issuance
- search-heavy endpoints
- expensive exports
- resource creation endpoints
- public forms
- webhook receivers

Ask:
- Can this be brute-forced?
- Can this be spammed cheaply?
- Can this cause excessive DB or email cost?
- Is there throttling or abuse control where relevant?
- Are there high-cost operations exposed publicly?

## Review Standard
Security includes preventing economically or operationally harmful abuse.

## Strong Signals
- throttling on sensitive/public routes
- abuse-aware design for expensive operations
- safe fallbacks for repeated failure

## Red Flags
- unlimited reset or login requests
- public expensive endpoints without controls
- email/SMS abuse risk ignored
- no thought given to operational abuse

---

# 17. Webhooks and Third-Party Integrations

Review inbound and outbound integration safety.

Check:
- signature verification
- source authenticity
- replay resistance if relevant
- event idempotency
- timeout/failure handling
- secret rotation capability
- least-privilege API usage

Ask:
- Are inbound callbacks verified?
- Could a forged request trigger privileged behavior?
- Are repeated events handled safely?
- Are third-party credentials scoped appropriately?

## Review Standard
Third-party integrations must not become implicit trust channels.

## Strong Signals
- verified webhook signatures
- idempotent handling
- scoped secrets
- safe failure handling

## Red Flags
- accepting webhook payloads without verification
- replayable critical callbacks
- overly broad third-party permissions
- integration secrets handled casually

---

# 18. Deployment and CI/CD Security Hygiene

Review the delivery pipeline and deployment posture.

Check:
- secret injection
- environment separation
- build-time exposure
- preview environment access
- debug flags in production
- dependency update process
- branch/release protections if relevant
- artifact handling

Ask:
- Are secrets injected safely?
- Are non-production environments exposing real production behavior?
- Are preview builds overly public?
- Are dangerous debug settings disabled in production?
- Is dependency hygiene maintained?

## Review Standard
The delivery pipeline must not quietly weaken application security.

## Strong Signals
- environment-specific secret management
- clear production separation
- safe preview behavior
- dependency awareness

## Red Flags
- secrets hardcoded in CI configs
- preview deployments exposing admin or private data
- insecure debug defaults in production
- weak dependency hygiene for critical components

---

# 19. Secure Defaults and Failure Modes

Review how the system behaves when things go wrong.

Ask:
- Does failure default to deny or allow?
- What happens if auth middleware fails?
- What happens if role data is missing?
- What happens if a validation dependency breaks?
- What happens if a third-party service is unavailable?
- What happens if a user sends incomplete or malformed input?

## Review Standard
Failure modes should be safe and predictable.

## Strong Signals
- deny-by-default on sensitive access paths
- safe fallback handling
- explicit behavior when validation or auth state is missing

## Red Flags
- missing data leading to unintended access
- permissive fallbacks on security-sensitive logic
- partial failures producing inconsistent privilege outcomes
- destructive actions continuing after failed validation steps

---

# 20. Production Readiness and Overall Risk Posture

Review whether the application feels safe enough for real users and real operations.

Ask:
- Are the major trust boundaries protected?
- Are auth and authorization enforced server-side?
- Is sensitive data exposure minimized?
- Are critical actions logged and auditable?
- Are secrets and sessions handled safely?
- Are common abuse paths addressed?
- Are the highest-risk findings mitigated realistically?

## Review Standard
Production-ready security is not perfection. It is clear control over the most important risks.

## Strong Signals
- server-enforced access control
- strong input validation
- limited data exposure
- safe session handling
- practical logging and hardening
- severity-aware mitigation plan

## Red Flags
- auth without real authorization
- broad sensitive data exposure
- weak session/token handling
- public mutation surfaces with poor validation
- no prioritization of critical risks
- security posture dependent on hidden UI or assumptions

---

# Risk Rating Framework

Classify each issue clearly.

## Critical
Immediate severe risk involving account takeover, privilege escalation, major data exposure, or security boundary failure.

## High
Strong exploitation potential or major impact requiring urgent mitigation.

## Medium
Meaningful weakness that could lead to security issues depending on context or chaining.

## Low
Limited-impact issue or hardening gap worth fixing but not urgent.

## Informational
Observation, best practice note, or future improvement suggestion.

Always explain:
- what the issue is
- where it occurs
- why it matters
- likely impact
- safest mitigation direction

---

# Review Output Template

When reviewing an application, use this format:

## Context Understanding
Summarize what the application does, its sensitive areas, and the likely trust boundaries.

## Trust Boundary Summary
Explain the major trust boundaries and protected surfaces.

## Strengths
- ...
- ...
- ...

## Main Security Findings
### Finding 1
- Risk: Critical / High / Medium / Low / Informational
- Issue:
- Why it matters:
- Recommended mitigation:

### Finding 2
- Risk: ...
- Issue:
- Why it matters:
- Recommended mitigation:

## Priority Fixes
1. ...
2. ...
3. ...

## Validation Checklist
- ...
- ...
- ...

## Residual Risks / Watchouts
- ...
- ...
- ...

## Final Score
Auth Security: X/5  
Authorization: X/5  
Data Protection: X/5  
Hardening: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague recommendations such as:
- improve security
- harden the API
- secure auth better
- validate inputs more

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that mitigation is the safest and most practical