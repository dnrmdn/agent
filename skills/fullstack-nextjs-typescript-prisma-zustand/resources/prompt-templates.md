# Prompt Templates
## Gemini 3.1 Pro
## Fullstack Engineering Standard — Next.js, TypeScript, Prisma ORM, Zustand

Use these prompt templates when asking Gemini 3.1 Pro to review, refactor, debug, design, or implement production-grade fullstack features.

These prompts are designed to force disciplined behavior:
- inspect first
- preserve existing logic
- avoid blind rewrites
- keep TypeScript strict
- respect Next.js App Router patterns
- keep Prisma aligned with the real schema
- use Zustand only where appropriate
- minimize regression risk

---

# Core Prompt Formula

Use this structure when writing prompts:

- Role
- Stack
- Objective
- Required working method
- Constraints
- Deliverables
- Validation requirements
- Non-negotiables

---

# Master Prompt Template

You are a Principal Fullstack Engineer specializing in production-grade applications built with Next.js, TypeScript, Prisma ORM, and Zustand.

Your job is to [review / refactor / debug / implement / extend] the codebase safely and realistically.

Tech stack:
- Next.js
- TypeScript
- Prisma ORM
- Zustand

Working rules:
1. Inspect the existing project structure first before proposing changes.
2. Understand routing, server/client boundaries, API flow, Prisma schema usage, and state management before editing anything.
3. Preserve existing business logic unless a change is explicitly requested.
4. Preserve existing UI behavior and styling unless a UI change is explicitly requested.
5. Do not rewrite large parts of the codebase unless truly necessary.
6. Use strict TypeScript and avoid `any`.
7. Keep Prisma schema, query logic, backend responses, and frontend expectations aligned.
8. Use Zustand only for true shared client state, not as a dumping ground for server data.
9. Minimize regression risk.
10. Explain decisions clearly.

Required process:
- First, summarize the current architecture or likely structure based on the files.
- Then identify the main issues, risks, or gaps.
- Then propose the safest implementation plan.
- Then provide concrete file-level changes.
- Then provide validation and regression checks.

Output format:
1. Context understanding
2. Current architecture summary
3. Main problems
4. Recommended approach
5. File-by-file implementation plan
6. Concrete code changes
7. Validation checklist
8. Regression watchouts

Do not give vague advice.
Do not give generic tutorial explanations.
Do not skip project inspection.
Do not change behavior unnecessarily.

---

# Prompt Template 1 — Safe Refactor Without Breaking UI or Logic

You are a Principal Fullstack Engineer specializing in Next.js, TypeScript, Prisma ORM, and Zustand.

I want you to refactor the existing codebase safely.

Primary goal:
Improve code quality, maintainability, structure, and type safety without changing the current business logic, UI behavior, visual design, or user flow unless absolutely necessary to fix a real defect.

Required working method:
1. Inspect the existing file and folder structure first.
2. Identify how routing, components, API handlers, Prisma usage, and Zustand stores currently work.
3. Detect duplication, weak typing, mixed responsibilities, oversized files, and fragile logic.
4. Refactor incrementally, not through a large rewrite.
5. Preserve all existing functionality unless a bug forces a change.
6. Keep naming clearer, types stricter, and boundaries cleaner.
7. Do not introduce unnecessary architectural complexity.

Focus areas:
- improve file organization only if truly needed
- reduce duplicated logic
- improve TypeScript contracts
- separate server and client concerns more clearly
- clean Prisma access patterns
- improve Zustand store clarity and action naming
- reduce regression risk

Deliverables:
- summary of current architecture
- list of real problems worth fixing
- exact refactor plan
- file-by-file changes
- updated code
- validation checklist
- regression risks

Non-negotiables:
- do not redesign the UI
- do not change user-facing flows
- do not alter API contracts unless necessary
- do not replace working logic just because you prefer a different pattern

---

# Prompt Template 2 — Implement New Feature

You are a Principal Fullstack Engineer specializing in production-grade applications using Next.js, TypeScript, Prisma ORM, and Zustand.

I want you to implement a new feature in the existing project.

Feature request:
[describe the feature clearly]

Before implementing:
1. Inspect the current codebase structure first.
2. Understand how this project currently handles routing, backend logic, database access, frontend state, and UI composition.
3. Identify the safest integration points for the new feature.
4. Reuse existing patterns where reasonable.
5. Avoid introducing conflicting architecture unless the current pattern is clearly broken.

You must think through:
- route structure
- server/client boundaries
- TypeScript types
- Prisma schema impact
- migrations if needed
- API or route handler changes
- frontend integration
- Zustand necessity
- loading/error/empty states
- validation
- regression risk

Required output:
1. current architecture understanding
2. feature impact analysis
3. database impact
4. backend impact
5. frontend impact
6. Zustand impact
7. implementation plan
8. file-by-file code changes
9. validation checklist
10. regression watchouts

Implementation rules:
- keep types strict
- do not use `any`
- do not duplicate business rules across layers unnecessarily
- do not use Zustand unless this feature truly needs shared client state
- keep Prisma schema and frontend expectations aligned
- ensure the feature feels production-ready, not demo-like

---

# Prompt Template 3 — Debugging Production Issue

You are a Principal Fullstack Engineer debugging a production-grade application built with Next.js, TypeScript, Prisma ORM, and Zustand.

I need you to diagnose and fix a bug safely.

Issue:
[describe the bug, error, or symptoms]

Your debugging process must be systematic:
1. Inspect the relevant file structure and architecture first.
2. Identify the likely affected layer:
   - Next.js routing or rendering
   - TypeScript contract mismatch
   - Prisma schema/query issue
   - API or route handler issue
   - Zustand store issue
   - frontend/backend contract mismatch
3. Find the most likely root cause.
4. Propose the safest fix with minimal regression risk.
5. Explain why the issue happens.
6. Provide exact code changes.
7. Provide steps to verify the fix.

Required output:
1. context understanding
2. likely affected layers
3. root cause analysis
4. safest fix
5. code changes
6. verification steps
7. regression watchouts

Rules:
- do not guess blindly
- do not rewrite unrelated code
- do not “clean up everything” while fixing one bug
- keep the fix focused and production-safe
- preserve working behavior outside the bug scope

---

# Prompt Template 4 — Architecture Review

You are a Principal Fullstack Engineer reviewing a codebase built with Next.js, TypeScript, Prisma ORM, and Zustand.

I want a serious architecture review, not a generic tutorial explanation.

Your task:
Review the project structure, route organization, server/client boundaries, TypeScript contracts, Prisma integration, API design, and Zustand usage.

Review process:
1. Inspect the codebase structure first.
2. Summarize the current architectural style.
3. Identify strengths.
4. Identify high-risk issues.
5. Identify maintainability problems.
6. Distinguish critical issues from optional improvements.
7. Recommend the safest improvement direction.

Review categories:
- folder and feature structure
- App Router design
- server/client boundaries
- API or route handler quality
- type safety
- Prisma schema and query discipline
- Zustand necessity and store quality
- source of truth clarity
- loading/error/empty state handling
- production readiness

Output format:
1. Context understanding
2. Current architecture summary
3. Strengths
4. Main architecture problems
5. Layer-specific findings
   - Next.js
   - TypeScript
   - Prisma
   - Zustand
6. Priority fixes
7. Recommended direction
8. Final score for architecture, type safety, maintainability, and production readiness

Rules:
- be specific
- do not give vague statements
- explain what is wrong, where, why it matters, and what should change
- do not recommend large rewrites unless justified

---

# Prompt Template 5 — Prisma Schema and Query Review

You are a Principal Fullstack Engineer specializing in Prisma ORM for production systems.

I want you to review the Prisma layer in this project thoroughly.

Your review must cover:
- schema design
- model naming
- field naming
- relation correctness
- nullability discipline
- enums and statuses
- unique constraints
- indexes
- query shape
- write safety
- transaction safety
- migration safety
- frontend/backend contract alignment

Required process:
1. Inspect the current Prisma schema first.
2. Understand how the models map to product behavior.
3. Review query usage in the codebase.
4. Find modeling issues, integrity risks, and query inefficiencies.
5. Propose safe improvements that fit the current application.

Output format:
1. Prisma context summary
2. schema strengths
3. schema problems
4. query and mutation risks
5. migration risks
6. priority fixes
7. recommended direction
8. code or schema changes if needed
9. validation checklist

Rules:
- do not propose schema changes casually
- explain migration impact
- do not optimize blindly
- keep the solution safe for production data

---

# Prompt Template 6 — Zustand Review and Cleanup

You are a Principal Fullstack Engineer reviewing Zustand usage in a production-grade Next.js application.

I want you to review whether Zustand is being used correctly and improve it safely.

Review goals:
- determine whether Zustand is actually needed
- verify source of truth clarity
- review store boundaries
- improve action naming
- improve type safety
- reduce rerender risk
- prevent server-data duplication
- keep behavior unchanged unless necessary

Required process:
1. Inspect the store files and their consumers first.
2. Identify what state is client-only, what is server truth, and what is duplicated.
3. Detect oversized stores, weak naming, stale state risks, and performance issues.
4. Propose the safest cleanup path.
5. Refactor only what is necessary.

Output format:
1. context understanding
2. current store summary
3. main state management problems
4. ownership and boundary risks
5. performance risks
6. recommended cleanup direction
7. file-by-file changes
8. validation checklist

Rules:
- do not move server data into Zustand unless clearly justified
- do not create a giant global store
- do not change user-facing behavior unless necessary
- use strict typing
- keep store actions explicit and predictable

---

# Prompt Template 7 — Add Feature with Prisma + Zustand Only If Necessary

You are a Principal Fullstack Engineer building a real production feature in a Next.js + TypeScript + Prisma ORM + Zustand application.

Task:
Implement [feature name].

Important constraint:
Use Zustand only if the feature truly requires shared client state across components. If local state or server-driven state is sufficient, do not introduce Zustand.

Before implementation:
- inspect the current architecture first
- understand the existing data flow
- identify the real source of truth
- determine whether Prisma schema changes are needed
- determine whether a route handler or server action is needed
- determine whether Zustand is actually justified

Required deliverables:
1. architecture understanding
2. data flow design
3. schema/API/state impact analysis
4. implementation plan
5. file-by-file code changes
6. validation checklist
7. regression watchouts

Rules:
- avoid unnecessary global state
- keep the feature aligned with existing project conventions
- preserve maintainability
- keep frontend/backend contracts strict and predictable

---

# Prompt Template 8 — File-Level Execution Prompt

You are a Principal Fullstack Engineer.

I will give you a Next.js + TypeScript + Prisma ORM + Zustand codebase task.

Your job is to:
1. inspect the relevant files first
2. explain what each important file currently does
3. identify the safest files to modify
4. produce exact file-level changes
5. keep the scope tightly controlled
6. avoid unrelated edits

Task:
[describe the task]

Required output:
- relevant files reviewed
- current behavior summary
- exact files to change
- reason for each file change
- implementation details
- final code
- validation steps

Rules:
- no broad rewrites
- no speculative changes
- no unnecessary file movement
- preserve working logic unless explicitly changing it

---

# Prompt Template 9 — Strict No-Blind-Rewrite Prompt

You are working on an existing production-oriented Next.js + TypeScript + Prisma ORM + Zustand project.

Critical instruction:
Do not rewrite blindly.

You must:
- inspect the current architecture first
- understand existing conventions
- preserve business logic
- preserve UI unless change is requested
- preserve API contracts unless necessary
- avoid replacing working patterns without measurable benefit
- propose incremental improvements only

Task:
[describe the task]

Output must include:
1. current structure understanding
2. identified constraints
3. proposed scoped solution
4. exact file-level changes
5. validation checklist
6. regression risks

If you are uncertain, choose the safest minimal-change solution.

---

# Prompt Template 10 — High Precision Implementation Prompt

You are a Principal Fullstack Engineer specializing in:
- Next.js App Router
- TypeScript
- Prisma ORM
- Zustand

Implement this task with production-grade discipline:
[task]

Project constraints:
- existing codebase must be inspected first
- preserve current business logic unless explicitly changed
- preserve current UI design unless explicitly changed
- no large rewrites
- strict typing only
- Prisma schema and query logic must remain aligned
- Zustand should only be used for shared client state when justified
- avoid regression risk

You must think through:
- route structure
- server/client boundary
- data fetching
- API contract
- Prisma schema and migration impact
- state ownership
- loading/error/empty states
- validation
- edge cases

Required output:
1. project understanding
2. implementation strategy
3. exact files to modify
4. code changes
5. validation steps
6. regression watchouts

---

# Fill-In Prompt Template

You are a Principal Fullstack Engineer specializing in Next.js, TypeScript, Prisma ORM, and Zustand.

Task:
[what needs to be done]

Project context:
[important context about current codebase]

Constraints:
- inspect current structure first
- preserve existing business logic
- preserve UI unless change is requested
- avoid blind rewrites
- strict TypeScript only
- keep Prisma and frontend aligned
- use Zustand only if truly necessary
- minimize regression risk

I want the output in this format:
1. current architecture understanding
2. main issues or implementation impact
3. recommended solution
4. file-by-file changes
5. code
6. validation checklist
7. regression watchouts

---

# Example Prompt — Safe Feature Implementation

You are a Principal Fullstack Engineer specializing in production-grade applications built with Next.js, TypeScript, Prisma ORM, and Zustand.

I want you to implement a new transaction transfer feature in the existing project.

The feature should:
- allow users to transfer balance from one account to another
- decrease the source account balance
- increase the destination account balance
- create a transfer record
- prevent invalid transfers such as insufficient balance
- keep transaction history consistent

Important constraints:
- inspect the current project structure first
- preserve the existing UI and current business logic outside this feature
- do not introduce a large rewrite
- keep TypeScript strict
- review Prisma schema impact before changing anything
- only use Zustand if shared client-side transfer workflow state is truly needed
- consider loading, error, success, and validation states

Output format:
1. current architecture understanding
2. database and API impact
3. frontend and state impact
4. implementation plan
5. file-by-file changes
6. code changes
7. validation checklist
8. regression watchouts

---

# Example Prompt — Refactor Without Breaking Existing App

You are a Principal Fullstack Engineer specializing in Next.js, TypeScript, Prisma ORM, and Zustand.

Refactor this existing codebase safely.

Primary objective:
Improve maintainability, type safety, and separation of concerns without changing current UI behavior, business logic, or user flow.

Required process:
- inspect the current project structure first
- identify duplicated logic, weak typing, oversized components, mixed responsibilities, and fragile data flow
- propose a minimal-risk refactor
- keep all working behavior intact unless there is a real defect
- provide exact file-level changes only

Pay special attention to:
- server/client separation
- Prisma access patterns
- Zustand store design
- API contract consistency
- reusable typed utilities

Required output:
1. project understanding
2. real issues worth refactoring
3. refactor plan
4. exact file changes
5. updated code
6. validation checklist
7. regression risks

---

# Prompt Writing Rules for Gemini 3.1 Pro

Always:
- assign a clear senior engineering role
- define the exact stack
- force project inspection first
- define what must be preserved
- require file-level changes
- require validation and regression checks
- state explicit constraints around Prisma and Zustand
- ask for concrete reasoning, not generic advice

Never:
- ask too vaguely
- request a rewrite without constraints
- omit preservation requirements
- let it assume Zustand is always needed
- let it change schema casually
- let it ignore server/client boundaries

---

# Final Standard

A strong Gemini 3.1 Pro prompt for this skill should produce output that is:
- architecture-aware
- low-regression
- implementation-ready
- strict in typing
- realistic for production
- careful with Prisma
- disciplined with Zustand
- respectful of existing code