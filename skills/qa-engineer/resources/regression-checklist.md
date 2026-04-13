# Regression Checklist
## Quality Engineering Standard — Shared Components, Related Flows, State Dependencies, and Release Risk Retesting

Use this checklist when:
- a feature has been changed
- a bug has been fixed
- a refactor has been merged
- a shared component has been updated
- an API contract has changed
- a schema or state layer has changed
- a release candidate needs focused regression coverage

This checklist is for production-grade applications where a change in one place can silently affect many related flows.

The goal is to evaluate:
- what nearby functionality may have broken
- what shared behaviors need retesting
- what reusable components need spot checks
- what state or data dependencies may have drifted
- whether release confidence is justified after change

Regression testing is not “retest the same thing once.”
Regression testing is “identify what else could have been impacted and verify it.”

---

# 1. Start by Understanding the Change

Before running regression checks, confirm:

- What changed?
- Was it a bug fix, feature addition, refactor, UI change, API change, schema change, or permission change?
- Which files or modules were touched?
- What was the intended outcome?
- What existing behavior was supposed to remain unchanged?
- What shared components or helpers were involved?
- What routes, flows, or roles depend on the changed area?

## Review Standard
Regression scope must be based on actual impact, not guesswork or overly narrow thinking.

## Red Flags
- retesting only the exact changed button or screen
- ignoring shared components or shared logic
- assuming a “small fix” has small impact
- not checking affected roles or related states

---

# 2. Retest the Original Issue First

When the change is a bug fix, first confirm:

- the original bug is actually fixed
- the steps to reproduce no longer fail
- the expected result now occurs
- the fix is stable on repeat attempts
- no new issue was introduced in the exact same area

## Review Standard
Never move to wider regression before confirming the primary fix works.

## Strong Signals
- original bug no longer reproduces
- expected behavior is clearly restored
- behavior remains stable across repeats

## Red Flags
- fix appears partial
- bug still reproduces under slight variation
- same issue returns after refresh/navigation
- fix introduced a new issue in the same flow

---

# 3. Identify the Regression Radius

Map how far the change could reach.

Possible regression radius:
- same component
- same form
- same module
- same API contract
- same state store
- same data model
- shared layout
- related feature using the same helper
- other roles using the same endpoint
- other screens using the same reusable component

Ask:
- What else depends on this logic?
- What other pages use this component?
- What other actions use this endpoint?
- What related flows rely on the same state or schema?
- What other roles touch this module?

## Review Standard
Regression should expand based on real dependency surface.

## Strong Signals
- shared dependencies identified clearly
- regression scope matches the change type
- related flows included intentionally

## Red Flags
- no dependency thinking
- shared code changed but only one page tested
- backend change made but only frontend happy path checked
- access-control change made but only one role tested

---

# 4. Shared Component Regression

If the change touched reusable UI or logic components, retest all major consumers.

Common shared components:
- buttons
- forms
- inputs
- selects/dropdowns
- modals
- drawers
- tables
- pagination
- tabs
- date pickers
- toast/snackbar systems
- navigation
- cards
- badges/status chips
- empty states

Ask:
- Which screens use this component?
- Did behavior, style, validation, disabled state, or layout change?
- Are consumers using different props or data shapes?
- Could one consumer still break while another works?

## Review Standard
A shared component fix or refactor requires consumer-level regression, not only local component testing.

## Strong Signals
- all major consumers spot-checked
- prop variants covered
- layout and interaction verified in context

## Red Flags
- reusable component changed without testing downstream usage
- one screen works but another consumer breaks
- visual state changed globally without full awareness
- disabled/loading/error states not rechecked across consumers

---

# 5. Form Regression

If a form changed, retest all form-sensitive behavior.

Check:
- required fields
- optional fields
- field defaults
- edit mode
- create mode
- validation timing
- submission state
- reset/cancel
- error messages
- success state
- double submit prevention

Ask:
- Did a fix for one field break another?
- Does edit mode behave differently than create mode?
- Are required rules still correct?
- Does submission still map data correctly?

## Review Standard
Forms are highly regression-prone because validation, state, and submission behavior are tightly connected.

## Strong Signals
- create and edit both validated
- required/optional logic consistent
- submission and reset remain stable

## Red Flags
- one validation fix breaks another field
- edit mode no longer preloads correctly
- success message works but data mapping changed
- form submits twice after async change

---

# 6. CRUD Regression

If the change touched data mutation or data display, retest the full CRUD circle.

Check:
- create
- read/list
- detail view
- update
- delete/archive
- post-refresh correctness
- summary/count updates
- filtering/sorting after mutation
- stale state cleanup

Ask:
- Does create still show in the list?
- Does update reflect in all relevant views?
- Does delete remove the correct record?
- Are totals/counts refreshed correctly?
- Is stale data still visible anywhere?

## Review Standard
A change to one CRUD stage often affects the others.

## Strong Signals
- all stages remain aligned
- data appears correctly after refresh
- list/detail/summary stay consistent

## Red Flags
- mutation succeeds but list stays stale
- delete works only visually but data persists
- update affects wrong row or summary
- counts and totals drift after change

---

# 7. API and Data Contract Regression

If route handlers, payload shape, or response structure changed, retest all dependent clients.

Check:
- frontend consumers
- empty response handling
- validation error handling
- loading state behavior
- null or optional fields
- list/detail responses
- affected filters or sort results
- client fallback behavior

Ask:
- Did the response shape change?
- Are all consumers still compatible?
- Does the UI handle missing or optional fields correctly?
- Did backend validation changes break frontend assumptions?

## Review Standard
Even a “small” API response change can cause broad client-side regressions.

## Strong Signals
- all known consumers still work
- error and empty states remain correct
- frontend assumptions match updated response

## Red Flags
- response changed silently
- one screen works while another breaks
- nullability mismatch now causes UI bugs
- validation messages or response codes changed without client retest

---

# 8. State Management Regression

If client state logic changed, retest state-sensitive behavior thoroughly.

Check:
- initial state
- persisted state
- reset behavior
- navigation away/back
- refresh behavior
- multi-step flows
- repeated actions
- stale state cleanup
- cross-component updates
- role/session change behavior

Ask:
- Did state ownership change?
- Does stale state survive unexpectedly?
- Are repeated transitions still correct?
- Do multiple components stay in sync?

## Review Standard
State regressions often appear after navigation, repetition, or cross-component use.

## Strong Signals
- state transitions remain predictable
- persisted values behave intentionally
- reset and cleanup work correctly

## Red Flags
- old state leaks into a new flow
- refresh creates contradictory UI
- cross-component state no longer syncs
- previous user/session state remains after context change

---

# 9. Role and Permission Regression

If auth, role checks, ownership logic, or visibility changed, retest across roles.

Check:
- signed-out behavior
- regular user behavior
- owner behavior
- shared user behavior if applicable
- admin behavior
- restricted user behavior
- expired session behavior
- UI visibility and actual result consistency

Ask:
- Did a permission fix for one role break another?
- Can the wrong role now see hidden actions?
- Can the correct role still complete the task?
- Does backend outcome match UI visibility?

## Review Standard
Permission-related fixes require regression across all affected roles, not just the role that reported the bug.

## Strong Signals
- correct users retain access
- restricted users remain blocked
- UI and outcome stay aligned

## Red Flags
- admin fix breaks regular user flow
- wrong role sees a CTA or gains action path
- UI hides action but direct behavior still succeeds or fails unexpectedly
- expired session state now behaves inconsistently

---

# 10. Navigation and Routing Regression

If layout, routing, guards, redirects, or page structure changed, retest navigation paths.

Check:
- direct route access
- in-app navigation
- back navigation
- redirect after action
- route guard behavior
- deep links
- modal routes if present
- login-required redirection
- return-to-page behavior

Ask:
- Does the user land on the correct page after action?
- Do direct links still work?
- Does a guarded route redirect correctly?
- Does browser back create broken state?

## Review Standard
Navigation regressions often appear only after realistic movement through the app.

## Strong Signals
- navigation remains predictable
- redirects and guards behave correctly
- back flow does not corrupt state

## Red Flags
- wrong redirect target after save/login/logout
- deep links broken after route refactor
- route guard loops
- back navigation returns to stale or invalid state

---

# 11. Loading, Error, and Empty State Regression

If async logic changed, retest the non-happy states too.

Check:
- loading indicators
- disabled state
- retry flow
- empty state
- validation error state
- backend failure state
- stale success/error persistence
- timeouts or delayed response behavior

Ask:
- Did a happy-path fix break error recovery?
- Do loading states still resolve?
- Are empty and failed states still distinct?
- Can the user retry cleanly?

## Review Standard
Regression coverage is incomplete if only success paths are retested.

## Strong Signals
- error and retry remain usable
- loading state clears correctly
- empty state still guides the user

## Red Flags
- infinite loading introduced
- stale success or error message remains
- empty state now blank or misleading
- retry no longer works

---

# 12. Responsive Regression

If UI layout, components, spacing, or shared design patterns changed, retest across breakpoints.

Check:
- mobile
- tablet
- desktop
- narrow screen overflow
- long text
- sticky elements
- modals and drawers
- primary CTA visibility
- table/list adaptation
- scroll interaction

Ask:
- Does the fix still hold on mobile?
- Are important controls hidden at smaller widths?
- Did a desktop layout adjustment break mobile spacing?
- Are sticky elements overlapping content?

## Review Standard
UI fixes or refactors can easily regress another breakpoint.

## Strong Signals
- layout stable at all target sizes
- CTA remains visible and usable
- no clipping or overlap affecting task completion

## Red Flags
- fix works only on desktop
- hidden controls on mobile
- overflow or clipping introduced
- sticky layers cover inputs or CTAs

---

# 13. Data Integrity and Summary Regression

If the change touches counts, balances, summaries, or computed values, retest dependent metrics.

Check:
- totals
- counts
- summaries
- balance calculations
- status counts
- dashboard cards
- history lists
- filtered metrics
- post-mutation recalculation

Ask:
- Did computed values update correctly?
- Do summaries match detailed records?
- Did a fix create inconsistent totals?
- Are filtered and unfiltered numbers both correct?

## Review Standard
Computed-value regressions damage trust even when raw records are technically present.

## Strong Signals
- totals and detail rows stay aligned
- values remain correct after create/update/delete
- filtered views reflect the right numbers

## Red Flags
- total differs from visible detail
- balance updates in one place but not another
- summary cards stale after mutation
- metric logic broken under filter changes

---

# 14. Release-Critical Flow Regression

Always retest the business-critical flows connected to the changed area.

Examples:
- login
- signup
- checkout
- order creation
- payment initiation
- balance transfer
- admin approval
- item creation/update
- save/publish flows
- access-protected routes

Ask:
- Does this change affect a release-critical path?
- If yes, has that flow been retested end to end?
- Is there any blocker-level failure introduced indirectly?

## Review Standard
Critical flows deserve explicit regression coverage even if they were not the original bug target.

## Strong Signals
- core path retested end to end
- release blockers ruled out
- common user journey still stable

## Red Flags
- critical path skipped because “it was unrelated”
- a low-level helper changed but checkout/login not retested
- release confidence based on narrow local testing only

---

# 15. Repeated-Action and Retry Regression

If async or mutation logic changed, retest repeated user behavior.

Check:
- double click
- rapid repeated submission
- retry after failure
- retry after success
- reopen and repeat flow
- back and repeat flow
- refresh and repeat flow

Ask:
- Does repeated use still behave safely?
- Can duplicates now be created?
- Does retry recover or corrupt state?
- Are disabled/locked states cleared correctly?

## Review Standard
Regression can hide in repeated behavior even when first-run behavior appears correct.

## Strong Signals
- duplicate prevention intact
- retry works predictably
- repeated usage stays consistent

## Red Flags
- repeated submission creates duplicates
- retry leaves stale status behind
- second attempt breaks after first success/failure
- repeated modal or form use carries stale state

---

# 16. Cross-Feature Dependency Regression

If the change touches shared domain logic, retest nearby features that rely on the same domain data.

Examples:
- changing transaction logic may affect dashboard summaries
- changing user role update may affect admin list and protected pages
- changing category logic may affect dropdowns, filters, forms, and reports
- changing auth/session logic may affect profile, protected routes, and API access

Ask:
- What other features consume this domain data?
- What dashboards or reports depend on the same logic?
- What configuration or settings pages may be impacted?

## Review Standard
Domain-level changes require domain-level regression coverage.

## Strong Signals
- dependent modules identified and spot-checked
- related dashboards/reports verified
- surrounding product surface still coherent

## Red Flags
- domain logic changed but only the entry form was tested
- reports and summaries ignored
- settings/configuration path no longer aligns with live feature behavior

---

# 17. Bug-Fix-Specific Regression Rule

For every bug fix, test at least:

- the exact original reproduction path
- one adjacent valid path
- one adjacent invalid path
- one refresh/navigation variant
- one repeated-action variant
- one related shared-component or shared-logic consumer if applicable

## Review Standard
A fix is not complete until the adjacent states around it are checked.

## Strong Signals
- fix survives nearby variations
- no collateral regression found
- confidence improves beyond one exact path

## Red Flags
- only the original steps retested
- no adjacent edge case checked
- hidden collateral issue appears immediately nearby

---

# 18. Regression Severity Thinking

Not all regressions are equal.

Use this thinking:

## Critical Regression
A previously working critical flow is now broken, corrupted, or unsafe.

## High Regression
A previously stable major feature is now unreliable or significantly wrong.

## Medium Regression
A secondary flow or shared behavior is now inconsistent or partially broken.

## Low Regression
A small non-blocking behavior or polish issue was introduced.

## Informational
A possible risk area needs more follow-up but no confirmed regression yet.

Always describe:
- what changed
- what previously worked
- what now fails
- who is affected
- whether the regression is directly tied to the recent change

---

# 19. Regression Output Template

When reporting regression coverage, use this format:

## Change Summary
Briefly explain what changed.

## Primary Verification
- Original issue retested:
- Result:
- Notes:

## Regression Areas Checked
- [Area 1] — Pass / Fail / Risk
- [Area 2] — Pass / Fail / Risk
- [Area 3] — Pass / Fail / Risk

## New Regression Findings
### Finding 1
- Severity:
- Issue:
- Steps to reproduce:
- Actual result:
- Expected result:
- Why it matters:

### Finding 2
- Severity:
- Issue:
- Steps to reproduce:
- Actual result:
- Expected result:
- Why it matters:

## Remaining Risk Areas
- ...
- ...
- ...

## Regression Confidence
High / Medium / Low

## Release Impact
No blocker / Minor risk / Major risk / Blocked

---

# 20. Final Regression Rule

Before concluding regression testing, ask:

- Did I retest only the changed line, or the changed behavior?
- Did I include shared dependencies?
- Did I check at least one adjacent valid and invalid path?
- Did I check role, state, and navigation impact where relevant?
- Did I verify no stale data or repeated-action issue was introduced?
- Am I confident nothing important silently regressed?

## Review Standard
Regression confidence should come from intentional coverage, not optimism.

## Strong Signals
- original issue verified
- dependency-aware retesting done
- no critical adjacent flow left unchecked
- release risk stated honestly

## Red Flags
- regression sign-off based on one happy-path check
- shared impact ignored
- release confidence overstated
- “works for me” used as regression evidence

---

# Final Rule

Do not give vague regression advice such as:
- retest related flows
- check nearby screens
- do some regression
- verify everything still works

Instead, always state:
- what changed
- what related areas must be checked
- why those areas are at risk
- what exact regression scenarios should be retested
- what level of release confidence is justified afterward