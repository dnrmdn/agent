# Bug Report Template
## Quality Engineering Standard — Reproducible, Actionable, Severity-Aware Bug Reporting

Use this template when reporting:
- functional defects
- validation issues
- state transition bugs
- data integrity issues
- UI bugs that affect usability or clarity
- access/role issues
- regression bugs
- release blockers

A bug report must help engineering:
- reproduce the issue quickly
- understand the impact
- identify affected areas
- prioritize correctly
- verify the fix confidently

A good bug report is:
- specific
- reproducible
- factual
- severity-aware
- scoped to one issue at a time where possible

---

# Full Bug Report Template

## Title
[Short, specific summary of the defect]

## Severity
[Critical / High / Medium / Low / Informational]

## Environment
- Platform:
- Browser / App Version:
- Device / Screen Size:
- Environment Type: [local / staging / production / preview]
- Build / Commit / Version:
- User Role / Account Type:

## Preconditions
- [State, setup, existing data, permissions, login state, or configuration required before reproducing]

## Steps to Reproduce
1. ...
2. ...
3. ...
4. ...

## Actual Result
[What actually happened]

## Expected Result
[What should have happened]

## Frequency
[Always / Intermittent / Rare / Unable to retest / X out of Y attempts]

## Impact
[Who is affected, what is blocked or degraded, and why it matters]

## Suspected Scope / Affected Area
[Feature, screen, module, endpoint, state, or shared component likely involved]

## Notes
[Any additional observation, workaround, edge-case note, or related behavior]

---

# Short Bug Report Template

Use this when a shorter format is enough but reproducibility is still clear.

## Title
[Specific bug title]

## Severity
[Critical / High / Medium / Low / Informational]

## Preconditions
- ...

## Steps to Reproduce
1. ...
2. ...
3. ...

## Actual Result
...

## Expected Result
...

## Impact
...

---

# Bug Title Rules

A strong title should include:
- the affected feature or page
- the broken behavior
- the condition if needed

## Good Examples
- Transfer form allows submission when source balance is insufficient
- Admin user list does not refresh after role change
- Login form shows success toast but session is not created
- Recent transactions table duplicates rows after filter reset
- Mobile checkout CTA is hidden behind sticky bottom bar
- Password reset link can still be used after successful reset
- Expense category dropdown becomes empty after switching account

## Weak Examples
- Button broken
- Page error
- Bug in dashboard
- Validation issue
- UI not good
- Sometimes cannot save

## Rule
The title should help someone understand the issue before opening the full report.

---

# Severity Guide

## Critical
Use when the issue causes:
- app crash in critical flow
- account, payment, or order-blocking failure
- destructive wrong-data behavior
- privilege/access failure
- unrecoverable corruption or blocking defect

Examples:
- User can delete another user’s data
- Checkout completes but creates incorrect order data
- Login succeeds visually but actually breaks account access
- App crashes on a core revenue-critical flow

## High
Use when the issue causes:
- major feature failure
- highly misleading behavior
- broken primary path with poor workaround
- repeated incorrect data handling
- major release risk in active flows

Examples:
- Save works inconsistently and loses data
- Edit action updates the wrong record fields
- Submission succeeds but backend state stays incorrect
- Main onboarding flow fails for a common user case

## Medium
Use when the issue causes:
- partial flow failure
- validation mismatch
- broken secondary path
- state handling issue
- usability issue affecting task completion
- meaningful responsive issue

Examples:
- Duplicate submission possible on slow network
- Form accepts invalid date combinations
- Error message remains after successful retry
- Mobile layout hides important helper text or field labels

## Low
Use when the issue causes:
- small inconsistency
- cosmetic problem with limited impact
- non-blocking wording issue
- polish problem with easy workaround

Examples:
- Misaligned badge in a low-traffic admin screen
- Inconsistent label capitalization
- Minor spacing issue with no task impact

## Informational
Use when:
- it is a suggestion
- it is a test risk note
- it is a non-blocking observation
- it is not yet confirmed as a defect

Examples:
- Copy could be clearer in first-time empty state
- This flow may need additional regression testing after refactor

---

# Preconditions Guidance

Always state preconditions when they matter.

Typical preconditions:
- user is logged in as admin
- user has at least one existing transaction
- session has expired
- screen width is mobile sized
- record already exists
- feature flag is enabled
- account is paired/shared
- form contains unsaved changes
- user balance is below transfer amount

## Good Preconditions Example
- Logged in as a regular user
- User has two active accounts
- Source account balance is Rp20.000
- Destination account exists
- App is opened on mobile width under 390px

## Weak Preconditions Example
- Open app
- Normal state

---

# Step Writing Rules

Steps must be:
- linear
- minimal
- reproducible
- specific

Avoid:
- vague actions
- mixing assumptions into steps
- combining multiple branches in one step

## Good Step Example
1. Log in as a regular user
2. Open the Transfer page
3. Select Account A as source
4. Select Account B as destination
5. Enter transfer amount `50000`
6. Click `Transfer`

## Weak Step Example
1. Try transfering normally
2. It errors sometimes
3. Check if amount is wrong

---

# Actual Result Rules

Actual result must describe:
- exactly what happened
- visible behavior
- system response
- incorrect data/state if known

## Good Examples
- The form submits successfully and shows a success toast, but the source account balance does not decrease after refresh.
- The submit button stays in loading state indefinitely and the user cannot retry.
- The modal closes immediately, but no record is created in the transaction history.
- The page redirects to login even though the session is still active.

## Weak Examples
- It is wrong
- Not working
- Buggy
- Error happened

---

# Expected Result Rules

Expected result must describe:
- the correct intended behavior
- what the user should see
- what data/system state should become

## Good Examples
- The transfer should be blocked and show an insufficient balance validation message.
- The edited role should be saved and the user list should refresh with the updated value.
- The loading state should end with either a success message or a recoverable error message.
- After successful reset, the used password reset link should no longer be accepted.

## Weak Examples
- It should work
- It should be normal
- No bug should happen

---

# Impact Writing Rules

Impact should answer:
- who is affected
- what is blocked or degraded
- whether there is a workaround
- why the issue matters now

## Good Examples
- Regular users can submit invalid transfer attempts, which creates incorrect financial behavior and reduces trust in account balances.
- Admin operators cannot reliably update user roles, which blocks operational account management.
- On mobile devices, the primary checkout action is hidden, preventing users from completing purchases without discovering a workaround.

## Weak Examples
- This is bad
- Please fix ASAP
- Important issue

---

# Suspected Scope / Affected Area Guidance

This section is optional but useful when evidence exists.

Possible entries:
- transfer form validation logic
- shared account balance update flow
- transaction summary refresh state
- user role update endpoint
- mobile sticky footer layout
- password reset token invalidation logic
- reusable modal state hook
- account session refresh logic

## Rule
State observations carefully. Do not pretend certainty if it is only a likely area.

Good phrasing:
- Likely affects the transfer validation layer or insufficient-balance guard
- May be related to stale list refresh after successful mutation
- Appears limited to mobile layout in the checkout footer area

---

# Frequency Guidance

Use one of:
- Always
- Intermittent
- Rare
- 1/1 attempts
- 3/3 attempts
- 2/5 attempts
- Unable to retest

This helps engineering judge stability and urgency.

---

# Bug Report Example 1 — Functional Bug

## Title
Transfer form allows submission when source balance is lower than transfer amount

## Severity
High

## Environment
- Platform: Web
- Browser / App Version: Chrome 136
- Device / Screen Size: Desktop 1440x900
- Environment Type: Local
- Build / Commit / Version: local dev build
- User Role / Account Type: Regular user

## Preconditions
- Logged in as a regular user
- User has two active accounts
- Source account balance is Rp20.000
- Destination account exists

## Steps to Reproduce
1. Open the Transfer page
2. Select the account with Rp20.000 as the source account
3. Select another active account as the destination
4. Enter `50000` as the transfer amount
5. Click `Transfer`

## Actual Result
The transfer is submitted successfully and a success message appears.

## Expected Result
The transfer should be blocked and the user should see a clear insufficient balance validation message.

## Frequency
3/3 attempts

## Impact
Users can create invalid transfer behavior that does not reflect real account limits, which can cause incorrect financial trust and inconsistent downstream reporting.

## Suspected Scope / Affected Area
Likely affects insufficient balance validation or transfer mutation guard logic.

## Notes
After page refresh, the balance behavior becomes inconsistent between the source account card and the transaction history.

---

# Bug Report Example 2 — UI / Responsive Bug

## Title
Mobile checkout CTA is hidden behind sticky bottom summary bar on 360px width

## Severity
Medium

## Environment
- Platform: Web
- Browser / App Version: Chrome 136
- Device / Screen Size: 360x800
- Environment Type: Staging
- Build / Commit / Version: latest staging build
- User Role / Account Type: Guest user

## Preconditions
- Cart contains at least one item
- Screen width is 360px

## Steps to Reproduce
1. Open the checkout page on 360px mobile width
2. Scroll to the payment section
3. Review the bottom area of the page

## Actual Result
The primary `Place Order` CTA is partially hidden behind the sticky summary bar and cannot be tapped reliably.

## Expected Result
The CTA should remain fully visible and tappable on mobile screens.

## Frequency
Always

## Impact
Mobile users may be unable to complete checkout, which directly affects conversion.

## Suspected Scope / Affected Area
Likely related to sticky footer layout spacing on smaller breakpoints.

## Notes
Issue was reproduced on both Chrome responsive mode and an Android device.

---

# Bug Report Example 3 — State / Feedback Bug

## Title
Login form remains in loading state after invalid credential response

## Severity
High

## Environment
- Platform: Web
- Browser / App Version: Chrome 136
- Device / Screen Size: Desktop
- Environment Type: Preview
- Build / Commit / Version: preview deployment
- User Role / Account Type: Logged-out user

## Preconditions
- Login page is open
- User has an existing account
- Incorrect password is available for testing

## Steps to Reproduce
1. Open the Login page
2. Enter a valid email address
3. Enter an incorrect password
4. Click `Login`

## Actual Result
The button enters loading state and stays disabled even after the invalid credential response returns.

## Expected Result
The loading state should end and the user should see a recoverable invalid credential error.

## Frequency
2/2 attempts

## Impact
Users cannot retry login without refreshing the page, which blocks access and makes the auth flow feel broken.

## Suspected Scope / Affected Area
Likely related to login mutation error handling or loading-state reset behavior.

---

# Quick Bug Report Template for Chat or Slack

Use this when you need a concise but still useful format.

## Title
[Specific bug title]

## Severity
[Critical / High / Medium / Low / Informational]

## Preconditions
- ...

## Steps
1. ...
2. ...
3. ...

## Actual
...

## Expected
...

## Impact
...

## Frequency
...

---

# Bug Report Anti-Patterns

Avoid these:

## 1. Vague title
Bad:
- Submit issue
- Dashboard bug

## 2. Missing reproduction
Bad:
- Sometimes this breaks

## 3. No expected result
Bad:
- It shows weird behavior

## 4. Inflated severity
Bad:
- Critical typo in helper text

## 5. Multiple unrelated bugs in one report
Bad:
- Modal alignment wrong, save button broken, and filter text too small

## 6. Emotional instead of factual wording
Bad:
- This is terrible and unusable

## 7. Guessing presented as certainty
Bad:
- Backend query is definitely broken

Better:
- Appears related to list refresh after mutation

---

# Final Rule

A strong bug report must make it easy to answer:
- What is broken?
- When does it happen?
- How do I reproduce it?
- What should happen instead?
- How bad is it?
- What area should I inspect first?