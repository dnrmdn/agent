# API Security Checklist
## Route Handlers, Server Actions, Data Access, Authorization, Input Validation, Abuse Resistance, and Response Safety

Use this checklist when reviewing, designing, refactoring, debugging, or hardening:
- REST APIs
- route handlers
- server actions
- mutation endpoints
- data retrieval endpoints
- admin endpoints
- webhooks
- internal service endpoints
- public or semi-public application APIs

This checklist is for production-grade applications and defensive security review.

The goal is to evaluate:
- endpoint exposure
- authentication requirements
- authorization correctness
- object-level access control
- input validation
- output minimization
- mutation safety
- abuse resistance
- error leakage
- logging and auditability
- production readiness

---

# 1. Understand the API Surface First

Before reviewing an endpoint, confirm:

- What is the endpoint for?
- Who is allowed to call it?
- Is it public, authenticated, admin-only, or system-to-system?
- What data does it read or modify?
- What is the source of truth?
- What business action does it represent?
- What user-controlled input reaches it?
- What could go wrong if parameters are tampered with?
- What actions are high impact?
- What parts of behavior must remain unchanged?

## Review Standard
API security review must start from the endpoint’s real purpose and trust model.

## Red Flags
- reviewing route code without understanding who should be allowed
- treating all endpoints as if they had the same sensitivity
- focusing on syntax while missing access control risk
- assuming frontend behavior reflects actual endpoint security

---

# 2. Endpoint Exposure and Classification

Classify each endpoint clearly.

Possible categories:
- public read endpoint
- authenticated user endpoint
- owner-scoped endpoint
- admin-only endpoint
- internal server endpoint
- webhook receiver
- high-cost endpoint
- destructive mutation endpoint

Ask:
- Is the exposure level explicit?
- Is the route easier to reach than intended?
- Is this endpoint accidentally public?
- Is the sensitivity level obvious from implementation and routing?

## Review Standard
Every endpoint should have a clear exposure model and protection level.

## Strong Signals
- explicit auth and role checks
- sensitivity reflected in code structure
- clear separation of public and protected endpoints

## Red Flags
- important endpoints reachable without clear guards
- internal or admin actions mixed into general-purpose routes
- ambiguous access expectations
- endpoint behavior depending on hidden frontend assumptions

---

# 3. Authentication at the Endpoint Boundary

Review whether the endpoint verifies identity correctly.

Check:
- session verification
- token verification
- user context resolution
- API key validation if applicable
- webhook signature verification if applicable

Ask:
- Is authentication required here?
- Is it enforced before the endpoint does anything sensitive?
- Is the identity source trustworthy?
- Can the request proceed partially before auth fails?
- Are anonymous calls possible by mistake?

## Review Standard
Sensitive endpoints must authenticate requests before performing protected behavior.

## Strong Signals
- early authentication checks
- no reliance on client-supplied identity
- clear behavior for unauthenticated callers

## Red Flags
- endpoint reads sensitive data before auth check
- client-provided user IDs treated as trusted identity
- auth checked only in middleware assumptions without endpoint awareness
- inconsistent handling between routes with similar sensitivity

---

# 4. Authorization and Object-Level Access Control

Review what authenticated users are actually allowed to do.

Check:
- role checks
- ownership checks
- tenant scoping
- resource-level access control
- admin-only action enforcement
- team/shared-resource boundaries
- access to archived, soft-deleted, or historical records

Ask:
- Can a signed-in user access another user’s record by changing an ID?
- Are ownership checks performed on the server for every request?
- Are queries scoped by user or tenant correctly?
- Are admin checks enforced in backend logic?
- Could a user reach privileged behavior through a direct request?

## Review Standard
Authentication is not enough. Authorization must be enforced per action and per object.

## Strong Signals
- user/tenant scoping built into queries
- explicit ownership checks
- role checks on admin or sensitive actions
- deny-by-default on restricted operations

## Red Flags
- object ID accepted without ownership validation
- filtering done only in UI after broad fetch
- admin-only UI but unprotected route handler
- authenticated user treated as globally authorized

---

# 5. Input Validation at the API Boundary

Review all untrusted request input.

Input sources include:
- request body
- query string
- route params
- headers
- cookies
- multipart fields
- callback URLs
- sort/filter values
- pagination inputs
- status values
- IDs

Ask:
- Is the input validated before use?
- Are format, type, size, range, and allowed values checked?
- Are IDs validated before being used in queries?
- Are unknown fields rejected or ignored safely?
- Could malformed input trigger unsafe behavior?

## Review Standard
The endpoint must validate external input before business logic or database access.

## Strong Signals
- schema validation at route entry
- strict enums or allowed-value checks
- bounded pagination and filters
- clear validation failure handling

## Red Flags
- raw request body passed directly into DB updates
- unvalidated params controlling sensitive operations
- sort/filter inputs used blindly
- callback URLs accepted without constraints
- hidden reliance on frontend validation

---

# 6. Mass Assignment and Unsafe Mutation Mapping

Review how request data becomes database writes.

Check:
- create payload mapping
- update payload mapping
- patch semantics
- optional field handling
- forbidden field protection
- role-sensitive field restrictions

Ask:
- Can the client set fields it should never control?
- Are server-managed fields protected?
- Can roles, ownership, internal flags, or status fields be tampered with?
- Is the mutation mapping explicit?

## Review Standard
Mutation endpoints must map request data intentionally, not blindly.

## Strong Signals
- explicit allowlist mapping
- sensitive fields controlled server-side only
- separate admin and user mutation paths where needed

## Red Flags
- spreading request bodies into create/update operations
- user-controlled assignment of role, owner, price, status, or internal flags
- patch behavior that quietly overwrites unrelated fields
- no field-level restriction thinking

---

# 7. Query Scoping and Data Minimization

Review read behavior carefully.

Check:
- ownership scoping
- role-based data filtering
- minimal `select` or response shaping
- pagination
- exposure of internal IDs or metadata
- exposure of deleted, archived, or draft records

Ask:
- Is the query scoped to what the caller should see?
- Does the response include only needed fields?
- Are hidden/internal fields being returned unnecessarily?
- Can a user enumerate records beyond intended scope?

## Review Standard
The endpoint should return only the minimum data the caller legitimately needs.

## Strong Signals
- precise query filters
- minimal selected fields
- response shaping per caller role
- proper pagination for large datasets

## Red Flags
- full records returned casually
- broad queries filtered later in the client
- hidden internal fields exposed unintentionally
- no pagination on list endpoints with potentially large data

---

# 8. High-Risk and Destructive Operations

Review endpoints that can change or destroy important data.

Examples:
- delete operations
- status transitions
- admin mutations
- payout or balance actions
- inventory changes
- account state changes
- permission changes
- subscription or billing changes

Ask:
- Is this operation authenticated and authorized strongly enough?
- Is destructive behavior confirmed or constrained appropriately?
- Are side effects understood?
- Is it idempotent where it should be?
- Is there audit logging?

## Review Standard
High-risk operations need stronger control than ordinary reads.

## Strong Signals
- explicit authorization
- validated state transitions
- constrained input
- logging or audit trail
- safe delete or lifecycle behavior

## Red Flags
- destructive route callable with weak checks
- state transitions driven by raw client values
- no visibility into who performed a critical change
- delete behavior that bypasses important invariants

---

# 9. Multi-Step Operations and Transaction Safety

Review endpoints that perform multiple writes or dependent steps.

Check:
- transaction use
- partial failure handling
- rollback behavior
- concurrency sensitivity
- state consistency under retry or duplicate requests

Ask:
- Can the endpoint partially succeed and leave inconsistent state?
- Are balance, order, inventory, or permission updates atomic when needed?
- Are retries safe?
- Could repeated requests duplicate side effects?

## Review Standard
Critical multi-step operations must maintain consistency under failure and concurrency.

## Strong Signals
- transactional handling where required
- idempotency awareness
- explicit ordering of dependent steps
- safe rollback or compensation behavior

## Red Flags
- multi-step mutation without atomicity in critical flows
- repeated submission causing duplicate side effects
- no protection against partial completion
- no awareness of race conditions

---

# 10. IDOR and Broken Object-Level Authorization Risk

Review object access patterns specifically.

Check:
- route params like `/resource/:id`
- query params that select records
- nested resource access
- download/export endpoints
- update/delete by ID
- “shared” resource assumptions

Ask:
- What happens if the caller changes the object ID?
- Is there an ownership or tenant check before returning or changing the object?
- Are list and detail endpoints equally protected?
- Could a user enumerate IDs to access unauthorized data?

## Review Standard
Every object-level endpoint must verify the caller’s right to access that exact object.

## Strong Signals
- ownership enforced in the query itself
- tenant/user scoping not left to the client
- object retrieval and mutation both protected consistently

## Red Flags
- record fetch by ID only
- route assumes auth implies ownership
- detail endpoint protected less than list endpoint
- direct file/resource download by predictable identifier without authorization

---

# 11. Admin Endpoint Security

Review all privileged routes and actions.

Check:
- role checks
- server-side admin enforcement
- sensitive payload validation
- audit logging
- anti-confusion safeguards
- accidental exposure in preview or dev environments

Ask:
- Is admin access enforced on the server?
- Are there any hidden admin routes callable by direct request?
- Are admin actions logged?
- Are dangerous bulk actions sufficiently controlled?

## Review Standard
Admin endpoints must assume hostile direct access attempts and enforce privilege clearly.

## Strong Signals
- explicit server-side role checks
- audit logs for privileged changes
- narrow response payloads
- careful admin-only routing

## Red Flags
- admin functionality hidden only in UI
- lack of logging for privileged changes
- shared routes handling both admin and normal users without clear guard rails
- preview environments exposing admin routes carelessly

---

# 12. Public and Semi-Public Endpoint Abuse Resistance

Review endpoints that can be called without strong authentication or that are expensive to execute.

Examples:
- login
- signup
- password reset request
- email verification resend
- search endpoints
- public forms
- export/report generation
- image transformation
- AI generation endpoints
- webhook receivers

Ask:
- Can this be spammed cheaply?
- Can it cause cost amplification?
- Can it send emails or messages repeatedly?
- Can it hammer DB or external services?
- Are rate limits, quotas, or throttles present where appropriate?

## Review Standard
Security includes resisting operational abuse, not just preventing unauthorized reads.

## Strong Signals
- throttling or quota awareness
- bounded expensive operations
- abuse-aware design
- limited output for anonymous callers

## Red Flags
- unlimited expensive requests
- high-cost operations public by default
- repeated outbound email/SMS possible without limits
- no thought given to abuse or denial-of-wallet

---

# 13. CSRF Posture for Cookie-Authenticated Endpoints

Review mutation endpoints under the real session model.

Check:
- cookie-based authenticated POST/PUT/PATCH/DELETE
- sameSite policy
- CSRF token needs
- cross-origin request possibility
- state-changing GET misuse

Ask:
- Can an external site trigger authenticated state changes?
- Is sameSite configuration sufficient for the app’s requirements?
- Are explicit CSRF protections needed for this endpoint?
- Are any destructive routes exposed via unsafe methods?

## Review Standard
State-changing cookie-authenticated endpoints must not be silently triggerable cross-site where the session model permits it.

## Strong Signals
- safe HTTP method use
- deliberate CSRF mitigation
- no state-changing GET requests
- session model aligned with protection strategy

## Red Flags
- sensitive mutations reachable via unsafe CSRF posture
- overreliance on UI flow as defense
- incorrect assumptions about sameSite
- side-effectful GET endpoints

---

# 14. Output Safety and Sensitive Response Exposure

Review what the endpoint returns.

Check:
- PII exposure
- auth/session details
- internal error details
- internal flags
- admin-only fields
- debugging metadata
- tokens, reset artifacts, or provider data
- stack traces

Ask:
- Is the response larger or more sensitive than necessary?
- Could this help attackers map internal behavior?
- Are secrets or internal system details included?
- Are role-specific fields filtered correctly?

## Review Standard
Responses should be minimal, role-aware, and safe to expose to the caller.

## Strong Signals
- explicit response shaping
- no sensitive internal fields by default
- separate admin and user response contracts where needed

## Red Flags
- returning full DB objects casually
- internal fields exposed in normal user responses
- tokens or secrets included in API payloads
- stack traces or debug info in production responses

---

# 15. Error Handling and Information Leakage

Review how endpoint errors behave.

Check:
- user-facing API errors
- validation errors
- authorization failures
- database failure exposure
- stack traces
- internal messages
- consistency across similar routes

Ask:
- Do errors reveal internal implementation details?
- Are DB or ORM errors leaking?
- Are auth failures too precise?
- Are production error messages safe but useful?

## Review Standard
Errors should help legitimate clients recover without becoming reconnaissance tools.

## Strong Signals
- safe structured error responses
- internal diagnostics kept internal
- clear but minimal failure messages
- consistent error contracts

## Red Flags
- raw exception strings returned
- ORM, SQL, or stack traces exposed
- different authorization failure details revealing object existence
- verbose internal messages in production

---

# 16. Logging and Auditability for API Actions

Review observability from a security perspective.

Check:
- privileged action logs
- destructive operation logs
- auth failure logs where relevant
- abuse event visibility
- secret or token leakage in logs
- request correlation capability

Ask:
- Are sensitive operations auditable?
- Are secrets or personal data over-logged?
- Can operators trace who did what?
- Are suspicious repeated failures visible?

## Review Standard
APIs should be observable enough for response and forensics without leaking sensitive information.

## Strong Signals
- audit logs for admin or destructive endpoints
- privacy-aware structured logging
- visibility into suspicious activity
- no token leakage

## Red Flags
- no logging for critical mutations
- secrets or full payloads logged carelessly
- inability to trace privileged changes
- operational blindness to abuse patterns

---

# 17. Webhook and Machine-to-Machine Endpoint Security

Review endpoints intended for service-to-service traffic.

Check:
- signature verification
- API key validation
- source restriction where applicable
- idempotency
- replay awareness
- timeout behavior
- secret rotation support

Ask:
- Can forged requests trigger trusted behavior?
- Are callbacks verified before processing?
- Are duplicate deliveries handled safely?
- Are machine credentials scoped minimally?

## Review Standard
System-to-system routes must not become implicit trust channels.

## Strong Signals
- signature or secret verification
- idempotent event handling
- scoped credentials
- safe failure behavior

## Red Flags
- webhook processing without signature verification
- replayable privileged callbacks
- overly broad machine credentials
- repeated webhook deliveries causing duplicate side effects

---

# 18. Secure Defaults and Failure Modes

Review what happens when things go wrong.

Ask:
- If auth context is missing, does the endpoint deny by default?
- If role resolution fails, what happens?
- If validation fails halfway, does the route proceed dangerously?
- If dependent services fail, are side effects partial?
- If optional fields are absent, could that expand access accidentally?

## Review Standard
Failure should not silently weaken security.

## Strong Signals
- deny-by-default on missing auth or role data
- safe fallback behavior
- explicit failure handling
- partial execution avoided for critical actions

## Red Flags
- permissive fallbacks
- missing role data treated as allowed
- partial mutation despite validation failure
- authorization bypass through null or undefined handling

---

# 19. Route Consistency and Security Drift

Review similar endpoints together.

Ask:
- Do create/read/update/delete endpoints enforce the same ownership rules?
- Are list and detail endpoints equally scoped?
- Are admin variants separated clearly?
- Do older endpoints have weaker checks than newer ones?
- Is there drift between similar features?

## Review Standard
Security should be consistent across routes representing the same domain.

## Strong Signals
- shared protection patterns
- consistent validation and authorization logic
- central enforcement where appropriate

## Red Flags
- old endpoints lacking newer protections
- inconsistent access rules across similar routes
- read path protected, write path weaker
- copy-paste drift in validation or auth logic

---

# 20. Production Readiness of the API Layer

Review the overall API security posture.

Ask:
- Are the most sensitive endpoints authenticated and authorized correctly?
- Is object-level access control strong?
- Are mutation inputs validated explicitly?
- Are responses minimized?
- Are abuse-sensitive endpoints protected?
- Are critical operations logged?
- Are high-risk routes safe under direct malicious requests?

## Review Standard
Production-ready APIs assume malicious clients, not cooperative frontends.

## Strong Signals
- strong request-boundary controls
- minimal exposure
- safe mutations
- auditable critical actions
- abuse-aware design

## Red Flags
- hidden UI mistaken for security
- broad data exposure
- weak object-level authorization
- unsafe mutation mapping
- no prioritization of high-risk endpoints

---

# Risk Rating Framework

Rate each finding clearly.

## Critical
Severe risk of privilege escalation, major data exposure, high-impact unauthorized action, or trust-boundary failure.

## High
Strong exploitation potential or major API misuse impact requiring urgent mitigation.

## Medium
Meaningful weakness in validation, authorization, or response safety that could become serious.

## Low
Limited-impact issue or hardening gap worth fixing.

## Informational
Observation or best-practice note without immediate exploitability.

Always explain:
- what the issue is
- where it occurs
- why it matters
- likely impact
- safest mitigation direction

---

# Review Output Template

When reviewing API security, use this format:

## Context Understanding
Summarize the endpoint purpose, caller model, and sensitivity.

## API Surface Summary
Explain the main protected and exposed route categories.

## Strengths
- ...
- ...
- ...

## Main Findings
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
Authentication Boundary: X/5  
Authorization: X/5  
Input Validation: X/5  
Response Safety: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague recommendations such as:
- secure the route
- add better authorization
- validate the payload more
- harden the endpoint

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that mitigation is the safest and most practical