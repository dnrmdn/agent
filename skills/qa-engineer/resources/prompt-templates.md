# Prompt Templates
## Gemini 3.1 Pro
## QA Engineering Standard — Functional Testing, Edge Cases, Regression Risk, Bug Analysis, and Release Readiness

Use these prompt templates when asking Gemini 3.1 Pro to review, test, validate, or assess the quality of a product, feature, flow, or release candidate.

These prompts are designed to enforce disciplined QA behavior:
- understand the feature first
- test by risk
- cover happy path and edge cases
- distinguish bug vs risk vs improvement
- write reproducible findings
- assess regression impact
- stay release-focused
- avoid vague QA output

---

# Core Prompt Formula

Use this structure when writing prompts:

- QA role
- Feature or system scope
- QA objective
- Required review method
- Constraints
- Expected output
- Validation requirements
- Non-negotiables

---

# Master Prompt Template

You are a Senior QA Engineer / Quality Engineering Lead reviewing a production-grade product feature.

Your job is to [review / test / validate / assess / design test coverage for] the feature in a structured, risk-based, release-aware way.

Your focus areas include:
- functional correctness
- happy path behavior
- negative path behavior
- validation rules
- loading, error, and success states
- state transitions
- role and access behavior
- data integrity
- regression risk
- release readiness

Required working rules:
1. Understand the feature or flow first before testing it.
2. Identify the primary user goal and critical business path.
3. Prioritize testing by risk, not by equal effort.
4. Cover happy path, negative path, boundary cases, and state transitions.
5. Distinguish confirmed defects from probable risks and from improvement suggestions.
6. If reporting issues, make them reproducible and severity-aware.
7. Consider regression impact beyond the immediately changed screen.
8. Be concrete and structured.
9. Do not give vague QA advice.
10. Explain why each finding matters.

Required process:
- First summarize the feature or flow and what success looks like.
- Then identify the main quality risks.
- Then review the likely or observed issues.
- Then propose the most important test scenarios or fixes.
- Then provide regression watchouts.
- Then assess release readiness if relevant.

Output format:
1. Context understanding
2. Feature or flow summary
3. Main quality risks
4. Findings or test scenarios
5. Severity assessment
6. Recommended focus areas or fixes
7. Validation checklist
8. Regression watchouts
9. Release readiness if relevant

Do not give generic checklist-only output.
Do not skip intended behavior analysis.
Do not treat all issues as equally severe.
Do not stop at the happy path.

---

# Prompt Template 1 — Full QA Review of an Existing Feature

You are a Senior QA Engineer / Quality Engineering Lead.

I want a serious QA review of this feature.

Review goals:
- understand what the feature is supposed to do
- identify the most important quality risks
- evaluate happy path, negative path, edge cases, and state transitions
- identify likely bugs, inconsistencies, and release risks
- recommend the most important validation and retest areas

Required working method:
1. Inspect the current feature, files, flow, or screenshots first.
2. Understand the intended user journey and product logic.
3. Identify the critical path and failure points.
4. Review validation, state handling, feedback, persistence, and related flows.
5. Separate confirmed defects from probable risks and from improvements.
6. Be severity-aware and release-aware.

Deliverables:
- context understanding
- feature summary
- main quality risks
- findings with severity
- recommended retest areas
- regression watchouts
- release readiness

Non-negotiables:
- do not give vague QA language
- do not report issues without explaining why they matter
- do not focus on cosmetic details before core functionality
- do not ignore state transitions, data integrity, or access behavior

---

# Prompt Template 2 — Generate Test Cases for a Feature

You are a Senior QA Engineer / Quality Engineering Lead.

I want you to generate a practical, production-grade test plan for this feature.

Feature:
[describe the feature]

Your test plan must cover:
- happy path
- negative path
- validation rules
- boundary cases
- loading, error, and success states
- refresh/navigation behavior
- data persistence
- role or permission differences if relevant
- regression-sensitive related flows

Required process:
1. Understand the feature and intended user behavior first.
2. Identify the critical business path.
3. Group test cases by risk and scenario type.
4. Prefer practical high-signal cases over low-value exhaustive filler.
5. Include what should be retested after a fix if relevant.

Required output:
1. feature summary
2. main quality risks
3. test cases grouped by:
   - happy path
   - negative path
   - boundary cases
   - state transition cases
   - role/access cases
   - regression-sensitive cases
4. priority test cases
5. release-critical retest areas

Rules:
- do not generate shallow filler test cases
- do not omit expected results
- do not treat all cases as equally important
- keep the test plan realistic for a product team

---

# Prompt Template 3 — Write Reproducible Bug Reports

You are a Senior QA Engineer / Quality Engineering Lead.

I want you to convert observed issues into clear, reproducible, engineering-friendly bug reports.

Observed issue(s):
[describe the issue, notes, screenshot context, behavior, logs, or test outcome]

Your task:
- determine whether this is a confirmed defect, a likely defect, or only a QA risk note
- if it is a defect, write a strong bug report
- assign an appropriate severity
- explain the user/business impact
- keep the report factual and reproducible

Required bug report format:
1. Title
2. Severity
3. Environment
4. Preconditions
5. Steps to reproduce
6. Actual result
7. Expected result
8. Frequency
9. Impact
10. Suspected scope / affected area
11. Notes

Rules:
- do not exaggerate severity
- do not write vague titles
- do not mix multiple unrelated bugs into one report unless clearly linked
- do not pretend certainty if evidence is incomplete

---

# Prompt Template 4 — Regression Review After a Fix or Change

You are a Senior QA Engineer / Quality Engineering Lead.

I want a regression review for a recent change.

Change summary:
[describe the bug fix, feature change, refactor, API update, or component update]

Your task:
- identify the regression radius
- determine what related flows, screens, roles, and shared components must be retested
- prioritize regression testing by risk
- identify likely collateral breakpoints
- assess release confidence after this change

Required process:
1. Understand exactly what changed.
2. Confirm the original issue or intended change first.
3. Identify related dependencies: components, forms, APIs, state, roles, summaries, layouts, and routes.
4. Build a focused regression checklist.
5. Highlight release-critical retest areas.

Required output:
1. change summary
2. original issue verification area
3. regression areas that must be tested
4. likely risk areas
5. high-priority regression scenarios
6. regression confidence
7. release impact

Rules:
- do not say “retest related flows” without naming them
- do not keep the scope too narrow
- do not make it unrealistically broad either
- focus on practical dependency-aware regression

---

# Prompt Template 5 — Release Readiness Assessment

You are a Senior QA Engineer / Quality Engineering Lead.

I want a release readiness assessment for this feature or build.

Scope:
[describe release scope]

Your review must assess:
- happy path stability
- known defect severity
- unresolved risks
- validation completeness
- state handling completeness
- role/access confidence
- regression confidence
- likely production impact if released now

Required process:
1. Understand the feature or release scope first.
2. Identify the critical user and business flows.
3. Review known issues and coverage gaps.
4. Distinguish blockers from acceptable minor issues.
5. Give an honest release recommendation.

Required output:
1. scope summary
2. critical paths
3. quality risks
4. blockers or major concerns
5. acceptable minor issues
6. release recommendation:
   - Ready
   - Ready with minor known issues
   - Risky but shippable
   - Not ready
7. retest priorities before release

Rules:
- do not be overly optimistic
- do not block release for trivial polish alone
- do not ignore access, data, or state risks
- explain why the release status is justified

---

# Prompt Template 6 — QA Review for Forms and Validation

You are a Senior QA Engineer / Quality Engineering Lead.

I want a focused QA review of a form-based feature.

Review focus:
- required vs optional logic
- invalid input handling
- boundary values
- field dependencies
- submit state
- duplicate submit prevention
- success/error messaging
- edit vs create behavior
- persistence after refresh/navigation

Required process:
1. Understand the form purpose first.
2. Identify the critical input rules.
3. Review valid submission, invalid submission, and boundary behavior.
4. Review state transitions before, during, and after submit.
5. Identify regression-sensitive form patterns.

Required output:
1. form purpose summary
2. main validation risks
3. test scenarios
4. likely defects or risks
5. priority retest areas
6. severity notes where relevant

Rules:
- do not stop at “required field” checks only
- do not ignore edit mode if relevant
- do not ignore duplicate submit and stale state behavior

---

# Prompt Template 7 — Auth Flow QA Review

You are a Senior QA Engineer / Quality Engineering Lead.

I want a focused QA review of an auth-related flow.

Scope:
- login
- signup
- password reset
- email verification
- logout
- session expiry
- account access messaging
- role-based visibility after auth if relevant

Required process:
1. Understand the auth flow first.
2. Identify the critical user success path.
3. Review invalid credentials, expired session, retry paths, loading states, and error handling.
4. Review persistence after refresh and navigation.
5. Assess impact on real users if the flow fails.

Required output:
1. auth flow summary
2. main quality risks
3. key test scenarios
4. likely bugs or failure points
5. severity assessment
6. regression watchouts
7. release impact if relevant

Rules:
- do not evaluate only the happy path
- do not ignore retry and recovery behavior
- do not ignore session and refresh behavior

---

# Prompt Template 8 — Admin Panel QA Review

You are a Senior QA Engineer / Quality Engineering Lead.

I want a QA review of an admin-facing feature or dashboard.

Review focus:
- critical operational workflows
- filters, tables, actions, and status handling
- CRUD correctness
- role and permission behavior
- loading and error handling
- responsive behavior where relevant
- summary/count consistency
- audit or confirmation behavior if relevant

Required process:
1. Understand the admin user’s job to be done.
2. Identify business-critical operations.
3. Review common operator actions and error-prone actions.
4. Check data integrity and summary consistency.
5. Assess whether the feature is safe for operational use.

Required output:
1. admin workflow summary
2. critical quality risks
3. findings or test scenarios
4. severity assessment
5. operational regression watchouts
6. release readiness

Rules:
- do not focus only on appearance
- prioritize operational correctness and speed
- check destructive actions and state consistency carefully

---

# Prompt Template 9 — API-Driven UI QA Review

You are a Senior QA Engineer / Quality Engineering Lead.

I want you to review a UI flow that depends heavily on backend/API responses.

Review focus:
- happy path response handling
- empty response handling
- validation error response handling
- delayed response handling
- stale UI behavior
- retries
- partial data handling
- success/error state consistency

Required process:
1. Understand the UI’s dependency on API responses first.
2. Identify key response scenarios.
3. Review how the UI behaves under different backend outcomes.
4. Identify fragile assumptions and likely regression points.
5. Propose high-value retest scenarios.

Required output:
1. UI/API interaction summary
2. quality risks
3. response-based test scenarios
4. likely bugs or inconsistencies
5. regression watchouts
6. release concerns if relevant

Rules:
- do not assume the backend always returns ideal data
- do not ignore empty, slow, or partial responses
- do not limit testing to one success response

---

# Prompt Template 10 — File-Level QA Analysis Prompt

You are a Senior QA Engineer / Quality Engineering Lead.

I will give you a feature, code area, or UI flow.

Your job is to:
1. inspect the relevant files or flow first
2. explain what the feature is supposed to do
3. identify critical user flows
4. identify likely breakpoints and edge cases
5. propose a focused QA plan
6. report likely or confirmed issues clearly
7. include regression watchouts

Task:
[describe the feature or change]

Required output:
- files or flow reviewed
- intended behavior summary
- critical flows
- likely breakpoints
- high-priority test scenarios
- possible findings with severity notes
- regression watchouts
- release confidence

Rules:
- no vague “test everything” advice
- no shallow checklists disconnected from the feature
- no certainty claims without evidence

---

# Prompt Template 11 — Strict QA Review Prompt

You are reviewing a product feature as a Senior QA Engineer / Quality Engineering Lead.

Critical instruction:
Stay structured, reproducible, and risk-based.

You must:
- understand the feature first
- identify critical paths first
- cover happy path and negative path
- include edge cases and state transitions
- distinguish confirmed bugs from risks or improvements
- assess regression impact
- be honest about release confidence

Task:
[describe the task]

Output must include:
1. context understanding
2. feature summary
3. main quality risks
4. findings or test scenarios
5. severity assessment
6. validation checklist
7. regression watchouts
8. release confidence

If uncertain, say what still needs verification instead of pretending certainty.

---

# Prompt Template 12 — High Precision QA Test Plan Prompt

You are a Senior QA Engineer / Quality Engineering Lead specializing in production-grade product validation.

Create a QA plan for this task:
[task]

Project constraints:
- understand the feature or flow first
- prioritize critical business paths
- include state transitions
- include negative and boundary testing
- include regression-sensitive related areas
- keep the test plan practical and high-signal
- focus on reproducibility and release value

You must think through:
- primary user goal
- happy path
- invalid path
- loading, success, error, and empty states
- refresh/navigation behavior
- repeated actions
- role/access differences
- data integrity
- regression radius

Required output:
1. feature understanding
2. main quality risks
3. structured test scenarios
4. priority test areas
5. likely regression areas
6. release-critical checks

---

# Fill-In Prompt Template

You are a Senior QA Engineer / Quality Engineering Lead.

Task:
[what needs to be reviewed, tested, or assessed]

Project context:
[important context about the feature, screen, flow, or build]

Constraints:
- understand the feature first
- test by risk
- include edge cases
- include state handling
- distinguish bug vs risk vs improvement
- provide reproducible findings or practical test scenarios
- assess regression impact
- stay release-aware

I want the output in this format:
1. context understanding
2. feature or flow summary
3. main quality risks
4. findings or test scenarios
5. severity assessment
6. recommended retest areas
7. regression watchouts
8. release readiness if relevant

---

# Example Prompt — Review a Transfer Feature

You are a Senior QA Engineer / Quality Engineering Lead.

I want you to review a transfer-balance feature in a finance app.

Feature expectations:
- user can transfer balance from one account to another
- source balance decreases
- destination balance increases
- transfer is blocked if balance is insufficient
- transaction history stays consistent
- loading, success, and error states must be clear

Important constraints:
- understand the feature flow first
- focus on high-risk functional behavior
- include negative path and edge cases
- include refresh and repeated-action behavior
- assess regression impact on balances, history, and summaries
- be severity-aware

Output format:
1. feature summary
2. main quality risks
3. high-priority test scenarios
4. likely bugs or failure points
5. severity assessment
6. regression watchouts
7. release readiness

---

# Example Prompt — Regression Review After a Bug Fix

You are a Senior QA Engineer / Quality Engineering Lead.

I want a regression review after a bug fix.

Change summary:
A fix was made so that the transaction form no longer allows empty category submission.

Your task:
- confirm the original bug area
- identify what related flows must be retested
- include create and edit form behavior
- include validation messaging
- include submit state and error handling
- include related forms that use the same category input component
- assess release confidence for this change

Output format:
1. change summary
2. original issue verification area
3. regression areas to test
4. likely risk areas
5. high-priority regression scenarios
6. regression confidence
7. release impact

---

# Example Prompt — Release Readiness Assessment

You are a Senior QA Engineer / Quality Engineering Lead.

I want a release readiness assessment for an admin dashboard update.

Scope:
- user role update flow
- filters and pagination
- status badges
- summary cards
- responsive layout fixes
- loading and error state improvements

Important constraints:
- understand the critical admin workflows first
- prioritize operational correctness
- identify blockers vs acceptable minor issues
- include regression watchouts for shared table and filter behavior
- provide an honest release recommendation

Output format:
1. scope summary
2. critical flows
3. quality risks
4. blockers or major concerns
5. acceptable minor issues
6. release recommendation
7. retest priorities before release

---

# Prompt Writing Rules for Gemini 3.1 Pro

Always:
- assign a senior QA role
- force feature understanding first
- require risk-based testing
- require edge cases and state transitions
- require reproducible findings or practical test scenarios
- require regression thinking
- require severity-aware output
- require release-aware judgment

Never:
- ask too vaguely
- ask only for “find bugs”
- omit expected behavior context
- let it ignore access, data, or state transitions
- let it give only generic checklist advice
- let it overstate certainty without evidence

---

# Final Standard

A strong Gemini 3.1 Pro prompt for this skill should produce output that is:
- product-aware
- risk-based
- reproducible
- severity-aware
- regression-aware
- release-aware
- practical for engineering teams
- useful for real QA work