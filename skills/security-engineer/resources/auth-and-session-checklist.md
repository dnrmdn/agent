# Auth and Session Checklist
## Authentication, Authorization-Adjacent Identity Flows, Session Security, Cookie Security, and Account Protection

Use this checklist when reviewing, designing, refactoring, debugging, or hardening:
- sign up
- sign in
- sign out
- session management
- cookie handling
- password reset
- email verification
- magic links
- OAuth login
- MFA flows if present
- account recovery
- session invalidation
- auth abuse resistance

This checklist is for production-grade web applications and APIs.

The goal is to evaluate:
- authentication safety
- session integrity
- cookie security
- account takeover resistance
- enumeration resistance
- token handling
- lifecycle correctness
- abuse resistance
- recovery safety
- production readiness

---

# 1. Understand the Auth Model First

Before making security recommendations, confirm:

- What auth methods are supported?
- Is auth password-based, OAuth-based, magic link-based, or hybrid?
- What session model is used?
- Are sessions stateless, database-backed, or hybrid?
- Are cookies or bearer tokens used?
- What account recovery flows exist?
- Are there privileged roles?
- Are there shared or delegated access flows?
- What sensitive actions depend on recent auth?
- What user experience constraints must remain?

## Review Standard
Auth review must reflect the actual identity model and product behavior.

## Red Flags
- giving generic advice without understanding the actual auth flow
- assuming all routes use the same session mechanism
- missing role-sensitive or admin-sensitive actions
- reviewing login only while ignoring recovery and invalidation flows

---

# 2. Sign-Up Flow Security

Review the account creation flow.

Check:
- input validation
- password rules if applicable
- email normalization if needed
- duplicate account handling
- signup abuse resistance
- email verification behavior
- post-signup session issuance
- referral or invite flow protection if present

Ask:
- Can signup be abused for spam or cost amplification?
- Are duplicate identities handled consistently?
- Is verification required before sensitive use?
- Does signup leak whether an email already exists?
- Are initial account defaults safe?

## Review Standard
Sign-up must create valid identities safely without enabling abuse or leaking unnecessary information.

## Strong Signals
- clear validation
- safe default role assignment
- verification-aware onboarding
- limited exposure of duplicate-account state
- throttling where relevant

## Red Flags
- unlimited signup requests
- unsafe default privileges
- account existence leakage
- inconsistent email casing/normalization behavior
- automatic trust granted before required verification

---

# 3. Sign-In Flow Security

Review login behavior carefully.

Check:
- credential validation
- password comparison safety
- auth error messages
- throttling or lockout design where relevant
- suspicious login visibility
- remembered session handling
- session issuance timing
- failed login logging

Ask:
- Can the login flow be brute-forced?
- Does the response reveal whether an account exists?
- Are login failures rate-aware?
- Are credentials handled only on the server where appropriate?
- Does successful login issue a safe session?

## Review Standard
Sign-in should resist brute force, reduce enumeration risk, and produce safe sessions.

## Strong Signals
- minimal auth error leakage
- meaningful throttling or abuse protections
- safe server-side handling of credentials
- controlled session issuance
- suspicious-failure visibility for operators

## Red Flags
- exact “email not found” vs “wrong password” differences
- unlimited login attempts
- weak auth timing distinctions if severe enough to matter
- credential handling in unsafe client contexts
- no visibility into repeated failed attempts

---

# 4. Password Policy and Credential Handling

Review password-based authentication quality.

Check:
- minimum password requirements
- password hashing
- password comparison path
- password update flow
- password reuse policy if relevant
- password change invalidation impact
- secure transport assumptions
- logging hygiene

Ask:
- Are passwords ever logged or exposed?
- Are hashes managed with a strong modern approach?
- Are old sessions invalidated when password changes?
- Is password update protected by recent auth where necessary?
- Are weak password rules causing obvious risk?

## Review Standard
Credentials must be stored, processed, and updated in a way that minimizes takeover risk.

## Strong Signals
- strong password hashing
- no credential exposure in logs
- safe password update flow
- invalidation of sensitive auth artifacts after password change

## Red Flags
- weak or outdated hashing choices
- passwords or reset values leaked to logs
- no session invalidation after password change
- weak update protection for password changes

---

# 5. Account Enumeration Resistance

Review whether auth flows reveal too much.

Surfaces to check:
- sign in
- sign up
- password reset request
- email verification resend
- magic link request
- invite acceptance
- account recovery

Ask:
- Can attackers tell whether an account exists?
- Are responses materially different?
- Are timing or UI differences excessive?
- Are support messages giving too much precision?

## Review Standard
Auth flows should avoid giving attackers easy account-existence signals unless product constraints strongly require otherwise.

## Strong Signals
- uniform recovery request responses
- generic but usable auth failure wording
- careful UI messaging
- backend behavior not leaking too much detail

## Red Flags
- precise existence messages
- different route behavior depending on account existence
- inconsistent reset or verification messaging
- resend behavior exposing registered state

---

# 6. Password Reset and Account Recovery

Review the full reset and recovery lifecycle.

Check:
- reset request flow
- token or artifact generation
- reset token expiration
- one-time use behavior
- replay resistance
- invalidation after success
- post-reset session behavior
- email content exposure
- device/session invalidation after reset

Ask:
- Are reset artifacts strong and short-lived enough?
- Can they be replayed?
- Are they invalidated after use?
- Does the reset flow expose whether an account exists?
- Are old sessions handled appropriately after reset?

## Review Standard
Recovery must restore access without creating an easier takeover path.

## Strong Signals
- short-lived reset tokens
- single-use reset artifacts
- generic reset request responses
- invalidation after successful password reset
- safe session handling post-reset

## Red Flags
- long-lived reusable reset links
- reset success not invalidating old sessions where required
- reset flow revealing registered emails
- weak token generation or weak storage practice
- missing replay protections

---

# 7. Email Verification and Identity Proof Flows

Review email verification or similar proof-of-control flows.

Check:
- verification token handling
- expiration
- resend behavior
- one-time use
- privileged feature gating until verified
- update-email verification logic
- session behavior after verification

Ask:
- Is email verification actually enforced where required?
- Can verification tokens be replayed?
- Does resending verification expose account state?
- Are privileged actions gated until verification is complete?

## Review Standard
Verification should meaningfully prove mailbox control and align with feature access rules.

## Strong Signals
- one-time expiring verification links
- resend behavior with minimal leakage
- explicit gating of sensitive features until verified
- safe update-email flow

## Red Flags
- verification present only as UI ceremony
- reusable verification links
- email change flows without strong verification
- feature gating inconsistent with verification state

---

# 8. OAuth and Social Login Safety

Review OAuth-based sign-in flows if present.

Check:
- provider identity linking
- callback validation
- redirect URI safety
- account linking logic
- duplicate account handling
- trust in provider email claims
- token exposure
- revoke/unlink behavior if supported

Ask:
- Can social login create duplicate or confused identities?
- Is account linking done safely?
- Are callback and redirect rules constrained?
- Are provider-derived identities mapped consistently?
- Is the email trust model explicit?

## Review Standard
OAuth must not create identity confusion, weak linking, or unsafe callback behavior.

## Strong Signals
- controlled callback handling
- consistent account linking rules
- minimal token exposure
- explicit handling of verified vs unverified provider email claims

## Red Flags
- weak account linking by guesswork
- open redirect behavior in auth callbacks
- duplicate account creation due to inconsistent identity mapping
- provider tokens exposed where unnecessary

---

# 9. Magic Link and Passwordless Flow Security

Review passwordless auth if present.

Check:
- magic link generation
- expiration
- one-time use
- replay protection
- device/session issuance
- email leakage behavior
- session invalidation logic
- deep-link safety

Ask:
- Can links be reused?
- Are links short-lived enough?
- Can links be intercepted and replayed dangerously?
- Is the flow exposing whether a user exists?
- Does link consumption produce safe sessions?

## Review Standard
Passwordless flows must be convenient without weakening identity assurance.

## Strong Signals
- short-lived single-use links
- safe issuance rules
- minimal account-state leakage
- clear session issuance and invalidation behavior

## Red Flags
- reusable magic links
- long-lived passwordless tokens
- broad login issuance without additional context checks where needed
- email existence leakage through request flow

---

# 10. MFA and Step-Up Authentication

Review multi-factor authentication if present.

Check:
- enrollment flow
- verification flow
- backup code handling
- recovery path
- reset/unenroll protection
- recent-auth requirements for sensitive changes
- step-up auth for critical actions if used

Ask:
- Is MFA enrollment protected?
- Are recovery paths weaker than MFA itself?
- Are backup codes protected and rotated?
- Are sensitive account changes gated by recent auth or MFA when needed?

## Review Standard
Additional factors should strengthen account protection, not add bypassable ceremony.

## Strong Signals
- secure recovery and backup code handling
- recent-auth for sensitive account changes
- explicit MFA-required or step-up-sensitive actions

## Red Flags
- MFA disable flow too weak
- insecure recovery bypass
- backup codes exposed or poorly managed
- no recent-auth protection for critical account changes

---

# 11. Session Issuance and Session Lifecycle

Review when and how sessions are created and destroyed.

Check:
- login session issuance
- signup session issuance
- reset/verification session behavior
- reauthentication behavior
- refresh or extension logic
- inactivity expiration
- absolute expiration if relevant
- logout behavior
- forced invalidation triggers

Ask:
- When are sessions created?
- When do they expire?
- Are they extended intentionally?
- What invalidates them?
- Are sessions still valid after password change, email change, role change, or account disable?

## Review Standard
Sessions must have a clear lifecycle with safe invalidation triggers.

## Strong Signals
- explicit expiration and invalidation rules
- intentional session extension logic
- meaningful logout and forced sign-out capabilities
- safe handling after critical account events

## Red Flags
- unclear session lifetime
- sessions remaining valid after password reset or privilege change
- logout only clearing local UI state
- session lifecycle hidden in unpredictable behavior

---

# 12. Cookie Security

Review cookie-backed session settings.

Check:
- `httpOnly`
- `secure`
- `sameSite`
- domain scope
- path scope
- cookie name isolation
- CSRF interaction model
- multi-subdomain behavior if relevant

Ask:
- Are auth cookies protected from JavaScript access?
- Are cookies sent only where needed?
- Is sameSite policy appropriate for the product?
- Are cookies properly secured in production?
- Is subdomain sharing intentional and safe?

## Review Standard
Cookie configuration must reflect the real session model and cross-origin needs safely.

## Strong Signals
- httpOnly for sensitive session cookies
- secure cookies in production
- deliberate sameSite policy
- constrained scope where possible

## Red Flags
- session cookies accessible to client JS unnecessarily
- insecure cookies in production
- overly broad domain scope
- sameSite behavior mismatched with actual auth flow
- cookie settings that quietly weaken CSRF posture

---

# 13. CSRF Posture for Authenticated Actions

Review CSRF risk in the actual session model.

Check:
- cookie-authenticated mutations
- sameSite behavior
- CSRF token strategy if needed
- form posts
- server actions
- third-party initiable requests
- logout or state-changing GET behavior if any exists

Ask:
- Can authenticated state-changing requests be triggered cross-site?
- Is sameSite sufficient for the app’s flow?
- Are explicit CSRF protections needed?
- Are any sensitive actions exposed to cross-origin trigger risk?

## Review Standard
State-changing routes must not be silently triggerable by external sites where the session model permits it.

## Strong Signals
- no unsafe state-changing GET behavior
- deliberate CSRF mitigation for cookie-authenticated mutations
- alignment between sameSite and actual product requirements

## Red Flags
- sensitive mutations accepting cross-site requests without proper protection
- overreliance on hidden frontend forms as defense
- misunderstanding sameSite behavior
- logout or destructive endpoints exposed carelessly

---

# 14. Session Storage and Client-Side Exposure

Review what auth-related data reaches the client.

Check:
- localStorage
- sessionStorage
- in-memory exposure
- client-visible session payloads
- serialized server props
- hydration payloads
- browser-accessible tokens
- debug exposure

Ask:
- Are tokens stored in localStorage without strong reason?
- Does the client see more identity/session data than necessary?
- Are privileged claims exposed unnecessarily?
- Can client scripts access auth artifacts that should remain server-only?

## Review Standard
Identity and session data should be minimized on the client.

## Strong Signals
- server-held secrets
- minimal client session surface
- only the necessary identity context exposed

## Red Flags
- browser-accessible refresh or session tokens
- overly broad client session payloads
- privileged claims exposed that invite misuse
- debug tooling leaking session values

---

# 15. Authorization-Adjacent Identity Changes

Review sensitive account-management operations.

Check:
- change email
- change password
- enable or disable MFA
- unlink social providers
- rotate credentials
- revoke sessions
- change role if admin workflow exists
- account deletion or deactivation

Ask:
- Do these actions require recent authentication?
- Are they logged?
- Are verification steps strong enough?
- Is confirmation required for destructive identity changes?
- Are old sessions invalidated where appropriate?

## Review Standard
Sensitive identity changes should require stronger assurance than ordinary browsing.

## Strong Signals
- recent-auth or step-up protection
- session invalidation after critical changes
- auditability
- confirmation and verification on sensitive changes

## Red Flags
- email/password change without strong verification
- MFA disable without robust proof
- session revocation missing after key changes
- critical identity operations logged poorly or not at all

---

# 16. Abuse Resistance for Identity Flows

Review whether auth routes are abuse-aware.

Check:
- login attempts
- signup attempts
- password reset requests
- email verification resend
- magic link issuance
- OTP or MFA challenge retries
- invite redemption
- account recovery endpoints

Ask:
- Can attackers spam these flows cheaply?
- Can the flow be brute-forced?
- Can it create excessive email or SMS cost?
- Is there throttling or backoff where needed?
- Are lockout rules safe and not easily weaponized?

## Review Standard
Identity flows must be protected against operational abuse as well as takeover attempts.

## Strong Signals
- throttling on sensitive auth endpoints
- cost-aware issuance limits
- balanced controls that resist abuse without breaking legitimate use

## Red Flags
- unlimited reset or login attempts
- unlimited email or link issuance
- no thought given to brute force on challenge steps
- lockout mechanisms that can be abused for denial-of-access

---

# 17. Error Handling and Information Leakage in Auth

Review what auth and session flows reveal.

Check:
- login errors
- reset request messages
- verification responses
- expired token responses
- OAuth callback errors
- session expiry messaging
- debug traces
- user-facing auth exceptions

Ask:
- Do errors reveal too much account state?
- Are expired or invalid token messages safe?
- Do auth errors leak internal implementation details?
- Are stack traces exposed in production?

## Review Standard
Auth errors should be helpful to legitimate users but not become reconnaissance tools.

## Strong Signals
- generic but usable messages
- no internal stack traces in public responses
- safe distinction between user guidance and internal diagnostics

## Red Flags
- detailed user existence disclosure
- raw auth library or DB errors shown to users
- production stack traces in auth routes
- excessively specific token-state messages where risky

---

# 18. Logging and Auditability

Review auth-related observability.

Check:
- login success/failure logging
- suspicious auth patterns
- password reset events
- email change events
- MFA enrollment/disable events
- session revocation events
- admin-forced auth events
- PII or secret leakage in logs

Ask:
- Are sensitive auth actions auditable?
- Are tokens or secrets ever logged?
- Are suspicious auth patterns visible to operators?
- Are logs privacy-conscious and still useful?

## Review Standard
Auth and session security should be observable without leaking secrets.

## Strong Signals
- audit logs for sensitive account changes
- useful failure visibility
- no secret leakage
- role-sensitive auth events recorded

## Red Flags
- tokens or reset artifacts in logs
- no audit trail for critical identity changes
- no operational visibility into abuse attempts
- excessive logging of personal data

---

# 19. Session Invalidation and Global Sign-Out

Review how session revocation works.

Check:
- sign out current session
- sign out all sessions
- revoke after password change
- revoke after email change
- revoke after account disable
- revoke after suspicious activity
- revoke after admin action where relevant

Ask:
- Can sessions be revoked meaningfully?
- Are old sessions invalidated after critical account events?
- Is there a way to end all active sessions when necessary?
- Is revocation consistent across devices?

## Review Standard
Users and operators should be able to reduce compromise window after sensitive events.

## Strong Signals
- current-session and all-session revocation support where appropriate
- explicit invalidation after high-risk changes
- predictable cross-device behavior

## Red Flags
- old sessions remain valid after credential changes
- no meaningful revoke-all path
- session revocation only affects UI, not backend validity
- stale sessions lingering indefinitely

---

# 20. Production Readiness of the Identity Layer

Review the overall auth/session posture.

Ask:
- Are auth flows abuse-aware?
- Are sessions scoped and protected correctly?
- Are sensitive identity changes strongly verified?
- Is account recovery safer than the attack it prevents?
- Are critical auth events observable?
- Is enumeration risk controlled?
- Is session invalidation strong enough for real incidents?

## Review Standard
Production-ready auth is not only about logging in successfully. It is about account safety, session integrity, and safe recovery under real-world conditions.

## Strong Signals
- safe auth lifecycle
- practical abuse resistance
- strong invalidation behavior
- limited client exposure
- recent-auth or step-up protection where needed
- auditability for critical identity changes

## Red Flags
- auth flows easy to enumerate or brute-force
- weak reset and verification tokens
- browser-accessible sensitive tokens
- no session invalidation after critical changes
- sensitive identity changes weakly protected

---

# Risk Rating Framework

Rate each issue clearly.

## Critical
Severe risk of account takeover, session compromise, privilege escalation through identity flows, or major auth boundary failure.

## High
Strong exploitation potential or major account/security impact requiring urgent mitigation.

## Medium
Meaningful weakness in auth/session design that could be exploited depending on context or chaining.

## Low
Limited impact auth/session issue or hardening gap worth fixing.

## Informational
Observation or best-practice suggestion without immediate risk.

Always explain:
- what the issue is
- where it occurs
- why it matters
- likely impact
- safest mitigation direction

---

# Review Output Template

When reviewing auth and session security, use this format:

## Context Understanding
Summarize the auth model, session model, and sensitive identity flows.

## Auth and Session Summary
Explain how login, session storage, recovery, and invalidation appear to work.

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
Authentication: X/5  
Session Security: X/5  
Recovery Safety: X/5  
Abuse Resistance: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague recommendations such as:
- improve login security
- secure sessions better
- harden password reset
- add better auth protection

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that mitigation is the safest and most practical