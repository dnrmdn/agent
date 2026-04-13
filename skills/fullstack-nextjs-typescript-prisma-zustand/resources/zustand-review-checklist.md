# Zustand Review Checklist
## Client State Management Standard — Zustand for Production-Grade Fullstack Applications

Use this checklist when reviewing, designing, refactoring, debugging, or extending Zustand state management in a production-grade application.

This checklist is meant for real client-state architecture, not tutorial examples.

The goal is to evaluate:
- whether Zustand is actually needed
- state boundary correctness
- store design quality
- type safety
- rerender risk
- persistence discipline
- async flow quality
- maintainability
- regression risk

---

# 1. Should Zustand Be Used Here?

Before reviewing store quality, first review whether Zustand is justified at all.

Ask:
- Does this state need to be shared across multiple distant components?
- Does this state need to survive route changes or page transitions?
- Does this state represent client-side workflow state?
- Does this state need lightweight persistence?
- Would local component state be simpler and more correct?
- Would server state or route params be a better source of truth?

## Review Standard
Zustand should only be used when it solves a real shared client-state problem.

## Strong Signals
- global UI state
- modal or drawer control across features
- multi-step client workflow state
- filters or selections shared across distant components
- lightweight persisted preferences
- optimistic UI state that must span multiple components

## Red Flags
- using Zustand for every state by default
- storing one-component-local state globally
- duplicating fetched backend truth unnecessarily
- using Zustand as a replacement for proper architecture
- keeping data in Zustand that should come from route or server

---

# 2. Source of Truth Clarity

Review whether the system clearly defines what Zustand owns.

Ask:
- What state is server truth?
- What state is client truth?
- What state is derived?
- What state is temporary?
- What state is persisted?
- Is the same concept stored in multiple places?

## Review Standard
Every important state value should have a clearly defined ownership model.

## Strong Signals
- explicit separation between server data and UI state
- clear ownership of filters, selections, toggles, and workflow state
- derived values computed from base state instead of duplicated

## Red Flags
- the same data stored in API cache, component state, and Zustand
- server-truth records copied into Zustand permanently without need
- derived state stored and manually synchronized
- unclear state ownership across pages and components

---

# 3. Store Scope and Domain Focus

Review whether each store has a clean and focused responsibility.

Ask:
- Does the store represent one domain or too many?
- Is the store small enough to understand quickly?
- Are unrelated concerns mixed together?
- Would splitting into smaller stores improve clarity?

## Review Standard
A store should have one clear job or a tightly related set of responsibilities.

## Strong Signals
- focused domain stores
- separate stores for separate concerns where appropriate
- easy-to-understand store boundaries

## Red Flags
- one giant global app store
- auth, modal, filters, cart, theme, and data records all in one store
- unclear domain ownership
- sprawling state shape that keeps growing without structure

---

# 4. State Shape Quality

Review the internal structure of the store.

Ask:
- Is the store shape easy to scan?
- Are values grouped logically?
- Are nested objects necessary?
- Is the data normalized enough?
- Is state duplication minimized?

## Review Standard
State shape should be simple, predictable, and easy to update safely.

## Strong Signals
- flat or intentionally structured state
- logical grouping
- minimal duplication
- names that reveal meaning

## Red Flags
- deeply nested state without reason
- repeated versions of the same value
- giant blobs of mixed state
- awkward state shape that makes updates fragile

---

# 5. Action Design and Naming

Review how the store mutates state.

Ask:
- Are actions explicit and intention-revealing?
- Do action names describe what they do?
- Are actions small and predictable?
- Are actions grouped logically?
- Is there hidden mutation-like behavior?

## Review Standard
Actions should read like domain operations, not vague implementation details.

## Strong Signals
- names like `setFilter`, `openModal`, `selectAccount`, `resetFormState`, `toggleSidebar`
- focused actions with clear behavior
- predictable update logic

## Red Flags
- vague actions like `handleData`, `setStuff`, `updateEverything`
- one action modifying many unrelated fields
- overly generic action design
- hidden side effects inside innocent-looking actions

---

# 6. Type Safety in Store Design

Review store typing quality.

Ask:
- Is state typed explicitly?
- Are actions typed clearly?
- Are nullable states handled intentionally?
- Are payload types meaningful?
- Is `any` avoided?
- Are action parameters validated by type shape?

## Review Standard
Zustand should be strongly typed to reduce regressions and misuse.

## Strong Signals
- explicit interfaces or type aliases for state and actions
- narrow payload types
- safe nullable handling
- clear function signatures

## Red Flags
- `any` in store state or actions
- action payloads typed too loosely
- weak null handling
- implicit assumptions about optional fields
- type assertions used to bypass correctness

---

# 7. Selectors and Subscription Discipline

Review how components read from the store.

Ask:
- Are components selecting only the state they need?
- Are selectors used consistently?
- Are broad subscriptions causing unnecessary rerenders?
- Are derived selectors extracted where helpful?
- Do components subscribe to the whole store without need?

## Review Standard
Store subscriptions should be as narrow as practical.

## Strong Signals
- focused selectors
- components subscribing only to relevant slices
- stable selection patterns
- clear separation of read concerns

## Red Flags
- components reading the entire store object
- avoidable rerenders from broad subscriptions
- repeated inline selection patterns that are hard to maintain
- no thought given to subscription granularity

---

# 8. Rerender Risk and Performance Awareness

Review whether Zustand usage causes avoidable rendering problems.

Ask:
- Will this update rerender too many components?
- Are unrelated components subscribed to the same values?
- Are large arrays or objects being replaced too often?
- Is derived state recalculated unnecessarily?
- Are UI-heavy screens exposed to broad store updates?

## Review Standard
Zustand should improve state flow without creating broad rerender costs.

## Strong Signals
- narrow subscriptions
- intentional update granularity
- minimal broad object replacement
- clear performance awareness in high-traffic UIs

## Red Flags
- store updates triggering too much UI churn
- broad selected objects passed through many components
- expensive render paths tied to noisy global state
- no performance thinking in list-heavy or dashboard-heavy UIs

---

# 9. Derived State Discipline

Review how computed values are handled.

Ask:
- Is derived state being stored unnecessarily?
- Can this value be computed from simpler base state?
- Is duplicated computed data being kept in sync manually?
- Are expensive derived values handled carefully?

## Review Standard
Prefer storing base truth and deriving the rest when practical.

## Strong Signals
- base state remains minimal
- computed values are derived intentionally
- duplicated state is minimized

## Red Flags
- totals, counts, labels, and filtered subsets stored redundantly without need
- manual synchronization of derived values
- stale derived data risk
- unclear distinction between base and computed state

---

# 10. Async Logic in Zustand

Review whether async flows are placed appropriately.

Ask:
- Is async logic in the store justified?
- Does the async action manage loading and error states clearly?
- Is server-truth data being over-centralized in the store?
- Are race conditions possible?
- Would this logic be better outside Zustand?

## Review Standard
Async logic in Zustand should be deliberate, limited, and easy to reason about.

## Strong Signals
- async actions only when shared client workflow truly needs them
- explicit loading and error handling
- clear update order and safe state transitions
- minimal coupling to unrelated state

## Red Flags
- store becoming a mini backend client for everything
- tangled async orchestration
- hidden side effects across multiple store fields
- race-prone async actions
- duplicated server fetching logic with weak state ownership

---

# 11. Loading, Error, and Success State Handling

Review store-backed UI states around mutations or workflows.

Ask:
- Are loading states explicit?
- Are errors represented clearly?
- Is success state handled intentionally?
- Can users recover after failure?
- Are transient states reset safely?

## Review Standard
Workflow state should be visible, predictable, and resettable.

## Strong Signals
- explicit `isLoading`, `error`, `status`, or domain-specific workflow states
- clear reset or recovery actions
- consistent lifecycle handling

## Red Flags
- hidden async status
- stale errors sticking forever
- unclear success completion handling
- state not reset between flows
- UI depending on undefined behavior after failure

---

# 12. Persistence Discipline

Review whether persistence is used correctly.

Ask:
- Should this state really persist across reloads?
- Is only the necessary subset persisted?
- Are sensitive values excluded?
- Is persistence versioning or migration considered if needed?
- Will persistence create stale data problems?

## Review Standard
Persist only what is necessary, safe, and stable.

## Strong Signals
- persistence limited to preferences, filters, or intentional workflow recovery
- minimal persisted shape
- careful handling of storage-safe values

## Red Flags
- persisting large server datasets
- persisting ephemeral UI noise
- persisting sensitive or risky values
- stale persisted state causing confusing UX
- no thought given to state invalidation after schema changes

---

# 13. Reset, Clear, and Lifecycle Safety

Review how store state is reset or cleaned up.

Ask:
- Can the store be reset predictably?
- Are workflow exits clearing stale state?
- Are logout or account-switch scenarios handled?
- Are form-related stores cleared when appropriate?
- Does navigation leave old data behind accidentally?

## Review Standard
State lifecycle must be explicit, especially in multi-step or account-aware products.

## Strong Signals
- reset actions exist where needed
- store cleanup follows user workflow
- account/session changes handled intentionally

## Red Flags
- stale previous-user state remains after auth changes
- modal or workflow state sticks unexpectedly
- no reset paths for temporary flows
- cross-feature leakage from persistent store content

---

# 14. UI State vs Domain State Separation

Review whether different types of state are mixed incorrectly.

Ask:
- Is simple UI state mixed with important domain workflow state?
- Would splitting the concerns improve clarity?
- Are modal flags, filters, and domain selections tangled together?
- Are business operations encoded into purely visual stores?

## Review Standard
UI control state and domain logic should remain understandable and appropriately separated.

## Strong Signals
- store boundary reflects actual usage
- visual control state does not pollute domain logic
- complex workflow state remains understandable

## Red Flags
- visual toggles mixed with critical business state in one store
- domain behavior hidden inside presentation-oriented actions
- store structure driven by component tree chaos instead of domain clarity

---

# 15. Relationship with Server Data

Review how Zustand interacts with fetched backend data.

Ask:
- Is server data being copied into Zustand unnecessarily?
- Is there a clear reason this server data is now client state?
- Does the UI depend on stale copied records?
- Is optimistic state clearly differentiated from actual server truth?
- Is backend refresh or invalidation handled safely?

## Review Standard
Server truth should remain server truth unless a clear client-state need exists.

## Strong Signals
- Zustand stores only UI-specific or workflow-specific client state
- copied server data has a deliberate purpose
- optimistic state is scoped and reversible

## Red Flags
- full API payloads dumped into Zustand by default
- indefinite duplication of backend truth
- stale store data used as if it were live server reality
- unclear resync behavior after mutations

---

# 16. Store Reusability and Extensibility

Review whether the store can grow safely.

Ask:
- Will future engineers understand how to extend this store?
- Is the store structured for small additions?
- Are patterns consistent?
- Is action design predictable?
- Is the store already too fragile to change safely?

## Review Standard
A good Zustand store should remain understandable as the product evolves.

## Strong Signals
- consistent naming and organization
- clean type structure
- easy-to-add actions without breaking patterns
- minimal hidden coupling

## Red Flags
- fragile update logic
- unclear state dependencies
- inconsistent action behavior
- every new feature requiring hacks in the same global store

---

# 17. Testing and Debuggability

Review whether the store is easy to reason about and validate.

Ask:
- Are actions deterministic enough to test?
- Is state transition logic understandable?
- Can bugs be traced without guessing?
- Are state changes explicit enough for debugging?
- Is the store too magical or too implicit?

## Review Standard
Stores should be easy to inspect, test, and debug under real product conditions.

## Strong Signals
- predictable actions
- explicit transitions
- domain-readable state shape
- minimal hidden coupling

## Red Flags
- action side effects spread across unrelated fields
- unclear transition order
- debugging requires stepping through many incidental updates
- state transition behavior depends on too much hidden context

---

# 18. Naming and Developer Experience

Review readability and maintainability from an engineering perspective.

Ask:
- Do state keys have clear names?
- Are actions easy to discover?
- Are store files named clearly?
- Is the difference between state values and action functions obvious?
- Will a new engineer understand the store quickly?

## Review Standard
Good Zustand design should reduce cognitive load for engineers as well as users.

## Strong Signals
- intention-revealing naming
- consistent action prefixes where useful
- clear file and hook naming
- state shape readable at a glance

## Red Flags
- vague names
- inconsistent action semantics
- mixed naming conventions
- store API that requires tribal knowledge

---

# 19. Refactor Safety

Review whether Zustand-related changes are being proposed safely.

Ask:
- Does the refactor preserve user-facing behavior?
- Is the scope controlled?
- Are state ownership changes acknowledged?
- Are selectors and consumers updated consistently?
- Is persistence impact considered?

## Review Standard
State refactors must minimize regression risk and preserve product behavior unless change is requested.

## Strong Signals
- scoped improvements
- explicit migration path for store changes
- careful update of selectors and consumers
- persistence compatibility awareness

## Red Flags
- rewriting store structure casually
- renaming state keys without considering all consumers
- silent behavior changes
- persistence breakage ignored
- broad state rewrites mixed with unrelated feature changes

---

# 20. Production Readiness

Review whether the Zustand layer is truly suitable for a real application.

Ask:
- Does the store solve a real problem clearly?
- Is the state model predictable?
- Are updates safe?
- Is performance acceptable?
- Is maintainability high enough for ongoing product work?
- Is the store likely to stay understandable after several more features?

## Review Standard
Production-ready Zustand is minimal, intentional, typed, and easy to reason about.

## Strong Signals
- clear purpose
- strong typing
- narrow subscriptions
- low duplication
- safe lifecycle handling
- scalable store boundaries

## Red Flags
- global state sprawl
- hidden side effects
- stale duplicated truth
- weak ownership model
- poor reset handling
- broad rerender risk

---

# Scoring Framework

Use this after reviewing the Zustand layer.

## 5 — Excellent
Clear purpose, strong boundaries, safe typing, narrow subscriptions, minimal duplication, production-ready.

## 4 — Strong
Good store design overall, with a few improvements needed, but maintainable and safe.

## 3 — Average
Functional but has state boundary, duplication, or maintainability issues that should be improved.

## 2 — Weak
Noticeable problems in store scope, ownership, or rerender behavior that increase risk.

## 1 — Poor
Overused, unclear, fragile state management with high regression and maintainability risk.

---

# Review Output Template

When reviewing Zustand usage, use this format:

## Context Understanding
Summarize what the store is meant to solve in the product.

## Store Summary
Explain the current store structure and ownership model.

## Strengths
- ...
- ...
- ...

## Main State Management Problems
- ...
- ...
- ...

## Ownership and Boundary Risks
- ...
- ...
- ...

## Performance and Rerender Risks
- ...
- ...
- ...

## Priority Fixes
1. ...
2. ...
3. ...

## Recommended Direction
Explain the cleanest and safest path forward.

## Final Score
Store Design: X/5  
Type Safety: X/5  
State Boundaries: X/5  
Performance Awareness: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague recommendations such as:
- improve the store
- use Zustand better
- optimize the state
- clean up the global store

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that solution is safest and most maintainable