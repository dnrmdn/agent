# QA Review Checklist
## Quality Engineering Standard — Functional Quality, Validation, State Transitions, Regression Risk, and Release Readiness

Use this checklist when reviewing, testing, validating, or assessing:
- web application features
- dashboards
- forms
- role-based flows
- CRUD modules
- checkout/order flows
- admin panels
- auth flows
- API-driven UI behavior
- release candidates
- regression-sensitive changes

This checklist is for production-grade product QA.

The goal is to evaluate:
- functional correctness
- validation behavior
- state transitions
- data integrity
- access and role behavior
- UI usability from QA perspective
- regression risk
- release confidence

---

# 1. Understand the Feature Before Testing

Before testing anything, confirm:

- What does the feature do?
- Who uses it?
- What is the primary user goal?
- What is the happy path?
- What are the critical failure points?
- What business rules must be respected?
- What related features may be affected?
- What parts of the system are high-risk?

## Review Standard
Testing should be based on real product intent, not random clicking.

## Red Flags
- testing without understanding expected behavior
- reporting issues without confirming intended flow
- focusing on trivial cases before core behavior
- missing business-critical paths

---

# 2. Happy Path Validation

Review whether the main intended flow works end to end.

Check:
- page loads correctly
- core action is available
- valid input is accepted
- action completes successfully
- success feedback is clear
- saved state remains correct after refresh/navigation
- output matches user expectation

Ask:
- Can a normal user complete the primary task?
- Does the feature behave correctly from start to finish?
- Does the final result persist correctly?

## Review Standard
If the happy path fails, the feature is not ready regardless of polish.

## Strong Signals
- smooth completion of primary user flow
- correct final state
- consistent visible confirmation

## Red Flags
- action appears to work but data does not persist
- success feedback is missing or misleading
- flow only works under a narrow ideal scenario

---

# 3. Negative Path and Invalid Input Testing

Review behavior under invalid or blocked conditions.

Check:
- empty fields
- invalid formats
- malformed values
- over-limit values
- unsupported combinations
- invalid IDs or URLs where relevant
- unauthorized actions
- invalid status transitions

Ask:
- Can invalid data be submitted?
- Are errors shown at the right time?
- Are invalid paths blocked safely?
- Are messages understandable?

## Review Standard
The system must reject bad input clearly and safely.

## Strong Signals
- invalid inputs blocked reliably
- practical validation messages
- incorrect submissions prevented before harmful effects

## Red Flags
- invalid data accepted
- silent failure with no explanation
- validation only partial or inconsistent
- backend and frontend validation behavior mismatched

---

# 4. Required vs Optional Field Logic

Review field requirement behavior carefully.

Check:
- required fields actually required
- optional fields do not block submission
- conditional requirements behave correctly
- helper text is accurate
- field labels match validation rules

Ask:
- Are users forced to fill the right fields only?
- Do conditional fields become required at the correct times?
- Are requirement rules consistent across UI and behavior?

## Review Standard
Requirement logic must be accurate, predictable, and understandable.

## Strong Signals
- clear required markers
- optional fields behave consistently
- conditional requirements activate correctly

## Red Flags
- required fields not enforced
- optional fields accidentally blocking submit
- mismatch between label and actual validation
- hidden required logic confusing users

---

# 5. Boundary and Edge Case Testing

Review limits and edge conditions.

Check:
- minimum values
- maximum values
- empty state
- one-item state
- many-item state
- very long text
- duplicate values
- unusual but valid combinations
- rapid repeated action
- incomplete or stale state

Ask:
- What happens at the extremes?
- Are limits enforced cleanly?
- Does the UI break under long or dense content?
- Are duplicates handled correctly?

## Review Standard
Edge cases should not quietly break data, layout, or flow correctness.

## Strong Signals
- stable behavior at min/max boundaries
- clean handling of long content and dense data
- duplicates treated intentionally

## Red Flags
- overflow, clipping, or truncation that breaks usability
- duplicate creation by accident
- edge cases causing invalid state or misleading output

---

# 6. Loading, Processing, and Disabled State Behavior

Review behavior during async actions.

Check:
- loading indicators
- disabled submit states
- button locking during submission
- duplicate click prevention
- skeletons or placeholders if relevant
- interim messaging
- retry visibility

Ask:
- Does the UI clearly show that work is in progress?
- Can the user submit multiple times accidentally?
- Is the system stuck in loading incorrectly?
- Is there a path to recover from failure?

## Review Standard
Async behavior must be visible, stable, and safe from duplicate actions.

## Strong Signals
- clear in-progress state
- duplicate submission prevented
- retry path where relevant
- no dead-end waiting state

## Red Flags
- no loading feedback
- double submission possible
- loading spinner never resolves
- user can trigger conflicting actions while processing

---

# 7. Success, Error, and Recovery States

Review state after completion or failure.

Check:
- success message clarity
- error visibility
- user recovery path
- state reset behavior
- partial success handling
- retry handling
- stale error persistence

Ask:
- Does the user know the action succeeded?
- Does failure explain what to do next?
- Are errors cleared appropriately after retry?
- Does the feature recover cleanly?

## Review Standard
Good QA covers after-action behavior, not just action triggering.

## Strong Signals
- clear success confirmation
- useful and accurate failure messages
- retry or correction path available
- stale errors do not linger confusingly

## Red Flags
- user cannot tell if action succeeded
- failure messages are vague or misleading
- errors persist after successful retry
- partial completion leaves the feature in a confusing state

---

# 8. Refresh, Navigation, and Persistence Testing

Review what happens across page changes.

Check:
- browser refresh
- navigation away and back
- route changes
- modal close/reopen
- session timeout during flow
- persisted filter or selection state where relevant
- data still correct after reload

Ask:
- Does the feature remain correct after refresh?
- Is saved data actually persisted?
- Do temporary states behave predictably?
- Is the user returned to a sane state after interruption?

## Review Standard
A feature should survive normal user navigation patterns without hidden breakage.

## Strong Signals
- persisted state behaves intentionally
- saved data remains accurate after refresh
- temporary state resets or persists correctly by design

## Red Flags
- UI shows stale data after navigation
- refresh loses critical saved result unexpectedly
- temporary state persists when it should clear
- interrupted flow causes inconsistent behavior

---

# 9. CRUD and Data Integrity Testing

Review create, read, update, and delete flows.

Check:
- create generates the correct record
- update changes the intended fields only
- delete removes or archives the correct item
- no duplicate records by accident
- list/detail state stays consistent
- counts and summaries update correctly
- stale items are removed from UI when needed

Ask:
- Was the correct record changed?
- Did unrelated data change accidentally?
- Is the latest state shown everywhere it matters?
- Are destructive actions scoped correctly?

## Review Standard
A feature is not correct if the data layer is inconsistent, even when UI looks fine.

## Strong Signals
- correct data mutation
- visible state updates stay aligned
- no silent duplication or stale rows
- destructive actions target only intended records

## Red Flags
- update appears successful but old data remains
- deletion affects wrong item or leaves stale UI behind
- counts, balances, or totals inconsistent after mutation
- duplicate creation under repeated click or refresh

---

# 10. Role, Access, and Permission Testing

Review behavior across different user types and access levels.

Check:
- signed-out user
- regular user
- owner of record
- shared user if applicable
- admin user
- restricted user
- expired session case

Ask:
- Can the wrong user access this feature?
- Are actions hidden and blocked consistently?
- Does the behavior match access rules?
- What happens when role or session changes during use?

## Review Standard
Access behavior must be tested from both UI and outcome perspective.

## Strong Signals
- clear role-specific behavior
- protected actions unavailable to the wrong users
- no misleading UI that pretends action is available when it is not

## Red Flags
- role-based UI differs from actual backend result unexpectedly
- wrong user can act on another user’s records
- admin/non-admin states inconsistent
- expired session behavior causes broken or misleading flows

---

# 11. State Transition Testing

Review how the feature behaves before, during, and after actions.

Check:
- initial state
- partial state
- pending state
- success state
- failure state
- retry state
- reopened state
- repeated state changes

Ask:
- Are state transitions predictable?
- Can the feature enter an impossible or broken state?
- Does repeated use degrade correctness?
- Do transitions match the product model?

## Review Standard
Many defects live in transitions, not in static states.

## Strong Signals
- clean progression between states
- no stale status leaks
- no impossible UI combinations
- repeated usage remains stable

## Red Flags
- UI stuck between states
- conflicting badges/messages/buttons shown together
- stale loading or disabled state remains
- repeated action creates invalid transitions

---

# 12. API-Driven UI Behavior

Review how the UI reacts to backend outcomes.

Check:
- success response handling
- validation error response handling
- empty response handling
- slow response handling
- partial data handling
- backend failure handling
- inconsistent response shape handling where relevant

Ask:
- Does the UI respond correctly to different API outcomes?
- Does the UI assume too much about the response?
- Is the error surfaced clearly?
- Are fallback states realistic?

## Review Standard
Frontend quality includes correct adaptation to real backend behavior.

## Strong Signals
- UI handles success, failure, and empty responses gracefully
- no crash or blank state under unusual but possible responses
- state updates remain coherent

## Red Flags
- UI breaks when response is empty or delayed
- backend failure leaves stale success UI
- invalid payload causes unhandled UI behavior
- response assumptions too fragile

---

# 13. UI Consistency and Usability from QA Perspective

Review whether visual issues affect usability or correctness.

Check:
- text overlap
- clipping
- broken alignment
- inconsistent labels
- inconsistent button text
- broken responsive layout
- hidden action due to overflow
- wrong disabled/active visual state
- unreadable values
- incorrect formatting

Ask:
- Does the user still understand and complete the task?
- Do visual issues block interaction or trust?
- Is the inconsistency severe enough to affect quality?

## Review Standard
QA should flag visual issues that affect usability, comprehension, confidence, or consistency.

## Strong Signals
- readable layout across states
- consistent button and label behavior
- visual clarity supports task success

## Red Flags
- important text or controls hidden
- amount/value formatting misleading
- status colors or labels inconsistent
- visual state does not match actual state

---

# 14. Empty State, No Data, and First-Time Use Behavior

Review what happens when there is nothing to show yet.

Check:
- first-time empty state
- filtered empty state
- no-result search state
- no-history state
- no-permission visible state if relevant
- CTA availability in empty state

Ask:
- Is the empty state helpful?
- Does it explain what to do next?
- Is the feature still understandable with no data?
- Is the difference between “no data” and “failed to load” clear?

## Review Standard
No-data experiences should still guide users clearly.

## Strong Signals
- clear empty state explanation
- next action available where appropriate
- distinct empty vs error behavior

## Red Flags
- blank screen or dead-end
- empty state confused with loading or error
- no guidance for first-time users
- missing CTA to progress

---

# 15. Responsive and Device-Oriented Testing

Review layout and interaction across relevant screen sizes.

Check:
- mobile layout
- tablet layout
- desktop layout
- narrow screen behavior
- long text on small screens
- sticky actions
- scroll behavior
- modal/bottom sheet behavior
- tap target size
- keyboard overlap if relevant

Ask:
- Does the feature remain usable on mobile?
- Are actions still reachable?
- Does layout collapse cleanly?
- Are key controls hidden or broken on smaller widths?

## Review Standard
Responsive issues are quality issues when they affect clarity or task completion.

## Strong Signals
- stable layout across breakpoints
- critical actions remain visible and usable
- no overflow breaking interaction

## Red Flags
- broken tables/cards on smaller screens
- clipped forms or hidden CTA
- overlapping text and controls
- sticky elements covering key inputs

---

# 16. Regression Risk Review

Review related areas likely to break.

Check:
- reused forms
- shared tables
- common modals
- filters and sorting
- list/detail pairs
- shared components
- auth wrappers
- navigation patterns
- data summaries or counters
- related role-based views

Ask:
- What else may break if this feature changed?
- Which reused patterns should be spot-checked?
- Are there hidden dependencies on this component or API?

## Review Standard
QA should identify where regression testing must extend beyond the changed file or screen.

## Strong Signals
- related surfaces identified clearly
- regression testing focuses on reused patterns and critical dependencies
- shared logic gets proper follow-up coverage

## Red Flags
- testing only the directly changed screen
- ignoring shared components
- missing regression checks on similar flows
- new feature breaks old behavior quietly

---

# 17. Bug Classification and Reporting Quality

Review whether issues are being documented clearly.

Check:
- bug title clarity
- reproduction quality
- expected vs actual result
- environment/context
- severity assignment
- scope awareness
- evidence references if available

Ask:
- Could engineering reproduce this quickly?
- Is the severity fair?
- Is the issue described as fact, not emotion?
- Are multiple bugs incorrectly mixed together?

## Review Standard
Bug reporting quality is part of product quality.

## Strong Signals
- exact, reproducible reports
- correct severity and impact explanation
- one issue per report where possible

## Red Flags
- vague issue titles
- missing expected result
- missing environment/context
- severity exaggerated without business basis
- one report combining unrelated defects

---

# 18. Release Readiness Assessment

Review whether the feature is safe enough to ship.

Check:
- happy path confidence
- severity of known bugs
- unresolved blockers
- critical path stability
- regression coverage confidence
- known workarounds
- role-sensitive behavior confidence
- error handling confidence

Ask:
- Is this ready for production?
- Are remaining issues acceptable?
- Are there unresolved blockers?
- If released today, what is the main risk?

## Review Standard
Release readiness must reflect actual confidence, not optimism.

## Strong Signals
- core paths stable
- no unresolved critical/high blockers in key flows
- known issues are minor and clearly understood
- regression risk assessed honestly

## Red Flags
- key path still unstable
- major unresolved data or permission defects
- release confidence based on limited testing
- unclear known-risk picture

---

# 19. Severity Framework

Rate issues clearly.

## Critical
- core business flow blocked or corrupted
- app crash in critical path
- destructive wrong-data behavior
- severe access/control failure
- unrecoverable high-impact defect

## High
- major feature failure
- incorrect data handling with strong impact
- broken primary flow with difficult workaround
- repeated major inconsistency in common usage

## Medium
- partial failure
- broken secondary path
- meaningful validation or state issue
- responsive/usability issue affecting task completion
- notable confusion or inconsistency

## Low
- small visual or wording issue
- low-impact inconsistency
- non-blocking polish issue
- easy workaround with low user impact

## Informational
- suggestion
- observation
- test-risk note
- improvement idea without confirmed defect

Always explain:
- what is wrong
- when it happens
- who it affects
- why it matters
- whether there is a workaround

---

# 20. Final Production Quality Check

Before concluding, ask:

- Does the main task work correctly?
- Are invalid paths safely handled?
- Are loading/error/success states complete?
- Are access differences correct?
- Is saved data accurate?
- Does refresh/navigation preserve correct behavior?
- Are likely regression areas covered?
- Would I be confident shipping this to real users?

## Review Standard
A feature is ready only when behavior, data, state, and usability hold together under realistic use.

## Strong Signals
- correct core flow
- stable edge-case handling
- clear state feedback
- no major regression signals
- honest release confidence

## Red Flags
- “works on one happy path only”
- state or data inconsistencies under normal usage
- release confidence based on assumptions
- unresolved high-impact defects hidden behind minor polish

---

# Review Output Template

When reviewing QA quality, use this format:

## Context Understanding
Summarize the feature, intended users, and primary flow.

## Feature / Flow Summary
Explain what is being tested and what matters most.

## Main Quality Risks
- ...
- ...
- ...

## Findings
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

## Priority Retest Areas
1. ...
2. ...
3. ...

## Regression Watchouts
- ...
- ...
- ...

## Release Readiness
Ready / Ready with minor issues / Risky but shippable / Not ready

## Final Score
Functional Quality: X/5  
Validation Quality: X/5  
State Handling: X/5  
Regression Confidence: X/5  
Release Confidence: X/5

---

# Final Rule

Do not give vague recommendations such as:
- test more
- check edge cases
- validate the form better
- review responsiveness

Instead, always state:
- what should be tested
- what failed
- how to reproduce it
- why it matters
- what should be retested after a fix