# Architecture Review Checklist
## Fullstack Engineering Standard — Next.js, TypeScript, Prisma ORM, Zustand

Use this checklist when reviewing, planning, refactoring, debugging, or extending a production-grade fullstack application built with Next.js, TypeScript, Prisma ORM, and Zustand.

This checklist is designed for real product systems, not tutorial projects.

The goal is to evaluate:
- architecture quality
- type safety
- maintainability
- backend/frontend alignment
- state boundaries
- database integration quality
- regression risk
- production readiness

---

# 1. Project Understanding Before Change

Before reviewing or changing anything, confirm:

- What type of project is this?
- What user-facing problem does it solve?
- What are the core business flows?
- What stack and architectural style are already in use?
- What must remain unchanged?
- What is the actual requested scope?

## Review Standard
No implementation should begin before understanding the current structure and product intent.

## Red Flags
- Starting code changes without inspecting structure
- Refactoring based only on preference
- Recommending rewrites without understanding current logic
- Ignoring the user’s instruction to preserve UI or business logic

---

# 2. Folder and Feature Structure

Review the overall codebase organization:

- Is the folder structure understandable?
- Is it organized by feature, layer, or route in a sensible way?
- Are related files grouped logically?
- Are feature boundaries clear?
- Are server and client responsibilities easy to locate?
- Are utils, hooks, components, services, and schemas placed intentionally?

## Review Standard
The structure should help future engineers reason about the product quickly.

## Strong Signals
- predictable folder naming
- clear feature grouping
- dedicated places for shared logic
- minimal confusion about file responsibility

## Red Flags
- random file placement
- very large folders with mixed responsibilities
- DB logic, UI logic, and API logic mixed together
- duplicated feature code across multiple folders
- unclear ownership of modules

---

# 3. Next.js App Router Structure

Review the route architecture:

- Are routes named clearly?
- Are nested routes meaningful?
- Are layouts used appropriately?
- Are parallel routes or route groups used only when justified?
- Is route structure scalable as features grow?
- Are server and client responsibilities appropriate within routes?

## Review Standard
The route tree should reflect product logic, not accidental growth.

## Strong Signals
- logical nesting
- consistent route conventions
- layouts used for shared page structure
- route groups used intentionally

## Red Flags
- route tree mirrors developer habits instead of product structure
- deeply nested routes without strong reason
- duplicated layout logic across pages
- unclear distinction between pages and shared UI sections

---

# 4. Server and Client Boundaries

Review how server and client components are separated:

- Is `use client` used only where required?
- Are server components handling server-friendly work?
- Are client components focused on interactivity and local UI state?
- Is sensitive logic kept out of the client?
- Are data-heavy operations done on the correct side?
- Are boundaries easy to understand?

## Review Standard
Server/client boundaries must be intentional, minimal, and safe.

## Strong Signals
- client components only when interactivity is needed
- data fetching close to server boundaries
- clean separation of server-only logic
- minimal hydration complexity

## Red Flags
- overuse of `use client`
- server-capable logic moved into client unnecessarily
- DB or secret-dependent logic exposed in client flow
- components with mixed concerns and unclear execution context

---

# 5. Data Flow and Source of Truth

Review how data moves through the system:

- Where does server truth live?
- Where does client state live?
- What is fetched from the backend?
- What is derived on the client?
- Are there duplicated sources of truth?
- Are form values, UI state, and persisted state properly separated?
- Is data flow easy to reason about?

## Review Standard
Every important piece of data should have a clearly defined ownership model.

## Strong Signals
- clear distinction between server state and client state
- minimal duplication
- predictable update paths
- frontend contracts aligned with backend responses

## Red Flags
- same data stored in multiple places without clear sync strategy
- client state pretending to be database truth
- derived data stored unnecessarily
- inconsistent update paths across features

---

# 6. API and Route Handler Quality

Review backend endpoints or route handlers:

- Are route handlers organized clearly?
- Are they named and scoped sensibly?
- Is request validation present where needed?
- Are response shapes consistent?
- Are status codes meaningful?
- Is error handling realistic?
- Is business logic placed in appropriate layers?

## Review Standard
APIs must be explicit, predictable, and aligned with frontend expectations.

## Strong Signals
- typed request/response handling
- clear validation
- consistent error structure
- thin handlers with extracted business logic when needed

## Red Flags
- massive handlers doing everything
- inconsistent response shapes
- hidden side effects
- no validation
- weak or generic error handling
- business rules duplicated between route handlers and frontend

---

# 7. TypeScript Architecture Quality

Review TypeScript usage as a structural tool:

- Are important domain types clear?
- Are input and output types explicit?
- Are nullable fields handled safely?
- Are response contracts consistent?
- Are props and state typed meaningfully?
- Is `any` avoided?
- Are unsafe assertions minimized?

## Review Standard
TypeScript should reduce ambiguity and prevent regressions.

## Strong Signals
- narrow, understandable interfaces
- typed helper functions
- meaningful return types
- consistent contracts between layers
- good null safety

## Red Flags
- frequent `any`
- large unstructured type blobs
- aggressive use of `as`
- duplicated incompatible types
- optional fields used without checks
- unclear response or payload contracts

---

# 8. Prisma Integration Architecture

Review how Prisma is used in the application:

- Is Prisma access centralized or at least structured?
- Are schema relationships reflected correctly in app logic?
- Are queries readable and intentional?
- Is overfetching avoided?
- Are create/update paths safe?
- Are transactions used when needed?
- Are schema assumptions aligned with frontend and backend behavior?

## Review Standard
Prisma should support a clean domain model and safe data operations.

## Strong Signals
- clean schema naming
- understandable relations
- intentional includes/selects
- safe mutation flows
- good separation between DB access and UI components

## Red Flags
- Prisma queries scattered randomly across many files
- overfetching nested relations by default
- frontend assumptions not matching schema reality
- weak handling of nullable relations
- no migration impact awareness

---

# 9. Zustand State Management Quality

Review whether Zustand is used correctly:

- Is Zustand necessary here?
- Is the store small and focused?
- Are actions explicit?
- Are selectors used where helpful?
- Is the store shape clean?
- Is persistence intentional?
- Is server truth being duplicated into the store unnecessarily?

## Review Standard
Zustand should solve a real shared client-state problem, not become a dumping ground.

## Strong Signals
- focused store domains
- typed state and actions
- minimal duplication
- selectors or bounded subscriptions where useful
- clear distinction between store state and fetched data

## Red Flags
- one giant global store
- storing large server datasets without reason
- async orchestration tangled into the store
- unrelated concerns mixed into one store
- duplicated backend truth kept in client state indefinitely

---

# 10. Component Architecture

Review component quality and responsibility:

- Are components appropriately sized?
- Are components reusable without being overabstracted?
- Are presentation and logic separated where useful?
- Are large feature components broken down sensibly?
- Are props understandable?
- Are client-only interactive pieces isolated when needed?

## Review Standard
Components should be easy to understand, reuse, and refactor safely.

## Strong Signals
- clear naming
- focused responsibilities
- predictable props
- small reusable UI building blocks where appropriate
- no unnecessary fragmentation

## Red Flags
- massive components with too many concerns
- deeply nested prop chains
- UI components directly handling DB logic
- duplicated components with minor variations
- over-engineered abstractions with unclear value

---

# 11. Forms, Validation, and Mutation Flow

Review how forms and write operations are handled:

- Are form states manageable?
- Is validation present at the correct layers?
- Are frontend and backend validation rules aligned?
- Are mutation success/error/loading states handled clearly?
- Is optimistic UI used carefully?
- Are invalid submissions prevented safely?

## Review Standard
Write flows must be safe, predictable, and user-friendly.

## Strong Signals
- clear form modeling
- aligned validation rules
- explicit success and error handling
- controlled mutation paths
- predictable reset/update behavior

## Red Flags
- mismatched frontend/backend validation
- unclear submission state
- weak error feedback
- mutation side effects hidden across many files
- forms directly mutating many unrelated states

---

# 12. Loading, Error, and Empty State Handling

Review system behavior outside the happy path:

- Are loading states visible and meaningful?
- Are empty states handled intentionally?
- Are errors surfaced clearly?
- Can users recover from failures?
- Are fallback states designed at both page and component level where needed?

## Review Standard
Production systems must handle incomplete, failed, and absent data gracefully.

## Strong Signals
- explicit loading UX
- clear empty states
- user-friendly error states
- retry or recovery paths where appropriate

## Red Flags
- blank screens
- technical errors leaked to users
- inconsistent loading behavior
- no empty states
- no error boundaries or recovery thinking

---

# 13. Reusability and Shared Logic

Review whether shared logic is extracted appropriately:

- Are utilities extracted where repetition is real?
- Are hooks used meaningfully?
- Are repeated payload mappings centralized where useful?
- Is business logic duplicated across layers?
- Are shared UI primitives consistent?

## Review Standard
Reuse should reduce duplication without hiding intent.

## Strong Signals
- extracted helpers with clear responsibility
- reusable hooks for repeated patterns
- shared domain mappers or validators where justified
- UI primitives reused consistently

## Red Flags
- repeated copy-paste logic
- premature abstraction
- helpers that are too generic to understand
- utility layers that hide business meaning
- multiple versions of the same shared pattern

---

# 14. Naming Quality

Review naming across the system:

- Are files named clearly?
- Are components named by role, not by appearance only?
- Are store actions explicit?
- Are Prisma models meaningful?
- Are helper names intention-revealing?
- Are route handlers named by domain behavior?

## Review Standard
Good naming reduces onboarding time and refactor risk.

## Strong Signals
- domain-aligned naming
- consistent action naming
- clear distinction between UI, service, and data functions

## Red Flags
- vague names like `handleData`, `temp`, `helper`, `stuff`
- component names that do not reflect purpose
- inconsistent store action naming
- technical names replacing domain meaning

---

# 15. Performance Awareness

Review whether the architecture avoids obvious performance issues:

- Are client components minimized where possible?
- Are unnecessary rerenders reduced?
- Are Zustand selectors or scoped subscriptions used when needed?
- Is overfetching avoided in Prisma?
- Are repeated expensive operations cached, memoized, or moved appropriately?
- Are large lists handled responsibly?

## Review Standard
Performance should be considered without premature optimization.

## Strong Signals
- controlled client rendering
- sensible fetch boundaries
- careful store subscriptions
- intentional query shaping
- list rendering awareness

## Red Flags
- everything rendered on client without need
- large unfiltered DB responses
- global store subscriptions causing broad rerenders
- repeated expensive calculations inside render paths
- avoidable waterfall fetching

---

# 16. Security and Sensitive Boundaries

Review basic safety in the architecture:

- Are secrets kept server-side?
- Is database access protected from accidental client exposure?
- Are auth-sensitive flows checked in the right layer?
- Are admin-only actions enforced server-side?
- Are dangerous actions validated and confirmed?

## Review Standard
Security-sensitive logic must not rely on frontend assumptions.

## Strong Signals
- protected server boundaries
- explicit access checks
- safe env usage
- guarded destructive actions

## Red Flags
- trusting frontend role checks alone
- exposing sensitive env values
- admin logic hidden only in UI
- mutation endpoints with weak protection
- destructive actions without safeguards

---

# 17. Refactor Safety

Review whether changes are being proposed safely:

- Does the refactor preserve business behavior?
- Does it avoid unnecessary file churn?
- Are changes scoped properly?
- Are typing improvements aligned with current logic?
- Are migrations or schema changes acknowledged explicitly?
- Are regression risks identified?

## Review Standard
A good refactor improves maintainability without breaking stable behavior.

## Strong Signals
- scoped changes
- preserved contracts
- explicit risk awareness
- validation steps included

## Red Flags
- mixing refactor with unrelated redesign
- large architectural rewrites without need
- silent changes to payloads or behavior
- schema changes introduced casually
- no regression analysis

---

# 18. Production Readiness

Review whether the system feels ready for real usage:

- Can a new engineer understand the system within reasonable time?
- Are core flows stable and well-structured?
- Are data, UI, and backend aligned?
- Are failure states handled?
- Are types strong enough to support maintenance?
- Is the architecture likely to scale in complexity without collapsing?

## Review Standard
Production-ready means maintainable under change, not just working today.

## Strong Signals
- clear architecture
- stable data contracts
- constrained state boundaries
- safe mutation flows
- strong typing and predictable structure

## Red Flags
- fragile cross-layer coupling
- too much hidden knowledge
- frequent implicit assumptions
- weak contracts
- unstable source-of-truth boundaries

---

# Scoring Framework

Use this after reviewing the project or feature.

## 5 — Excellent
Strong architecture, clear boundaries, good typing, safe data flow, low regression risk.

## 4 — Strong
Solid architecture with a few improvement areas, but generally maintainable and production-ready.

## 3 — Average
Usable architecture, but several structural issues may slow scaling or increase regression risk.

## 2 — Weak
Noticeable design problems in structure, typing, state flow, or backend/frontend alignment.

## 1 — Poor
High-risk architecture. Unclear boundaries, fragile logic, weak contracts, and likely maintenance problems.

---

# Review Output Template

When reviewing architecture, use this format:

## Context Understanding
Summarize the project, current stack, and requested scope.

## Current Architecture Summary
Explain the existing structural approach as clearly as possible.

## Strengths
- ...
- ...
- ...

## Main Architecture Problems
- ...
- ...
- ...

## Layer-Specific Findings
### Next.js
- ...

### TypeScript
- ...

### Prisma
- ...

### Zustand
- ...

## Priority Fixes
1. ...
2. ...
3. ...

## Recommended Direction
Explain what should be improved and why.

## Regression Watchouts
- ...
- ...
- ...

## Final Score
Architecture: X/5  
Type Safety: X/5  
Maintainability: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague recommendations such as:
- improve architecture
- clean up the structure
- use better typing
- optimize state management

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that solution is the safest and most appropriate