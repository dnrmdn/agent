# Prisma Review Checklist
## Database and ORM Standard — Prisma ORM for Production-Grade Fullstack Applications

Use this checklist when reviewing, designing, refactoring, debugging, or extending Prisma schema, migrations, queries, relations, and database integration in a production-grade application.

This checklist is meant for real systems, not tutorial examples.

The goal is to evaluate:
- schema quality
- relational correctness
- data integrity
- migration safety
- query quality
- backend/frontend contract alignment
- long-term maintainability
- production risk

---

# 1. Domain Modeling Quality

Review whether the schema reflects the real product domain correctly:

- Do model names match real business concepts?
- Are models separated by domain responsibility?
- Is the schema understandable without guessing?
- Are core entities represented clearly?
- Does the schema reflect how the product actually works?

## Review Standard
A good schema should describe the product’s domain clearly and predictably.

## Strong Signals
- model names match business language
- entities are distinct and purposeful
- relationships reflect real workflows
- no confusing placeholder naming

## Red Flags
- vague model names
- one model doing too many unrelated jobs
- domain meaning hidden behind technical naming
- schema shaped around short-term implementation hacks

---

# 2. Model Naming and Field Naming

Review naming consistency and clarity:

- Are model names singular and meaningful?
- Are field names explicit?
- Are relation names understandable?
- Are booleans named clearly?
- Are timestamps and status fields consistent?

## Review Standard
Naming should reduce ambiguity and support onboarding.

## Strong Signals
- `User`, `Order`, `Transaction`, `Payment`
- `createdAt`, `updatedAt`
- `isActive`, `isArchived`, `status`

## Red Flags
- names like `Data`, `Temp`, `Info`, `Value`
- unclear booleans like `flag`, `state`
- inconsistent timestamp naming
- relation names that require guessing

---

# 3. Primary Keys and Identity Strategy

Review how entity identity is handled:

- Does each model have a clear primary key?
- Is the ID type appropriate for the project?
- Are public IDs and internal IDs separated when needed?
- Are composite keys used only when justified?
- Are unique identifiers aligned with actual product rules?

## Review Standard
Identity strategy should be stable, predictable, and safe for long-term growth.

## Strong Signals
- clear `id` primary key
- intentional use of `cuid`, `uuid`, or autoincrement
- unique constraints aligned with business rules

## Red Flags
- unstable identity assumptions
- composite IDs without strong need
- missing unique constraints for business-critical entities
- public-facing logic tightly coupled to internal IDs without consideration

---

# 4. Relation Design Quality

Review relations across models:

- Are one-to-one relations correct?
- Are one-to-many relations modeled properly?
- Are many-to-many relations explicit when needed?
- Are relation names clear where ambiguity exists?
- Are optional vs required relations justified?

## Review Standard
Relations must reflect product truth, not convenience shortcuts.

## Strong Signals
- clear foreign key ownership
- explicit relation naming when multiple relations exist
- join tables used intentionally where business logic needs them

## Red Flags
- unclear ownership
- bidirectional confusion
- optional relations used to hide uncertainty
- many-to-many shortcuts that make future requirements harder
- relation fields that do not match actual business rules

---

# 5. Nullability and Optional Field Discipline

Review nullable fields carefully:

- Is each nullable field truly optional in the business domain?
- Could nullable values create invalid product states?
- Are optional relations intentional?
- Are nullable fields documented by naming or behavior?
- Is nullability aligned with frontend/backend logic?

## Review Standard
Nullability must be deliberate, not lazy.

## Strong Signals
- required fields are truly required
- optional fields exist only where business rules justify them
- nullable relations reflect real lifecycle stages

## Red Flags
- excessive nullable fields
- nullable used to avoid validation work
- backend assumes field exists while schema allows null
- optional fields that create impossible-to-reason-about states

---

# 6. Enums, Status Modeling, and Domain Constraints

Review status and classification fields:

- Are enums used where a controlled finite set exists?
- Are status values meaningful?
- Are enum names stable and domain-relevant?
- Is status logic aligned with application flow?
- Are invalid status transitions prevented elsewhere in the system?

## Review Standard
Enums should improve clarity and prevent invalid states.

## Strong Signals
- statuses like `PENDING`, `ACTIVE`, `CANCELED`, `EXPIRED`
- classification enums for bounded categories
- stable naming conventions

## Red Flags
- free-text status values
- enum values that reflect UI wording instead of domain state
- overlapping statuses with unclear meaning
- too many statuses without workflow clarity

---

# 7. Defaults and Automatic Fields

Review defaults and generated fields:

- Are sensible defaults applied?
- Are `createdAt` and `updatedAt` handled consistently?
- Are booleans and counters initialized intentionally?
- Are default enum values safe?
- Are defaults aligned with expected business behavior?

## Review Standard
Defaults should reduce invalid states and improve predictability.

## Strong Signals
- `createdAt @default(now())`
- `updatedAt @updatedAt`
- safe enum defaults
- booleans with explicit defaults

## Red Flags
- missing defaults for obvious lifecycle fields
- defaults that create misleading behavior
- counters or flags starting from ambiguous values
- backend logic depending on defaults that are not defined

---

# 8. Unique Constraints and Business Rules

Review data uniqueness and rule enforcement:

- Are unique constraints aligned with real business requirements?
- Are compound uniques used where appropriate?
- Does the schema prevent duplicate records that should not exist?
- Are natural keys protected if needed?
- Are uniqueness rules consistent with application logic?

## Review Standard
Business-critical uniqueness should be enforced at the database level whenever appropriate.

## Strong Signals
- email unique for users
- compound unique constraints for domain-specific combinations
- duplicate prevention built into schema

## Red Flags
- uniqueness enforced only in frontend logic
- duplicate-prone schemas
- compound business rules not encoded in DB when they should be
- inconsistent uniqueness assumptions between backend and frontend

---

# 9. Indexing Strategy

Review indexes from a usage perspective:

- Are frequently queried fields indexed?
- Are foreign keys indexed appropriately?
- Are search and filter-heavy fields supported?
- Are indexes aligned with real query patterns?
- Are there missing indexes likely to cause performance issues?

## Review Standard
Indexing should reflect actual application access patterns, not guesswork.

## Strong Signals
- indexes on common filter/sort fields
- indexes on relation fields
- compound indexes for repeated query patterns

## Red Flags
- no indexes beyond defaults
- missing indexes on heavy query paths
- over-indexing without query evidence
- indexes that do not match real filters or sorts

---

# 10. Schema Normalization vs Practicality

Review structural balance:

- Is the schema normalized enough to avoid duplication?
- Is it still practical for product development?
- Are deeply nested relations avoided unless necessary?
- Are denormalized fields used intentionally when justified?
- Is the data model too abstract for the actual app?

## Review Standard
The schema should be normalized enough for integrity, but practical enough for real product delivery.

## Strong Signals
- clean separation of entities
- limited duplication
- intentional denormalization where necessary
- clear tradeoffs

## Red Flags
- over-normalization that complicates common queries
- excessive duplication with sync risk
- premature modeling for future scenarios that may never exist
- schema optimized for theory instead of product needs

---

# 11. Query Shape and Fetching Discipline

Review Prisma query patterns in code:

- Are `select` and `include` used intentionally?
- Is overfetching avoided?
- Are nested relations loaded only when needed?
- Are list queries appropriately shaped?
- Are expensive query paths obvious and reviewed?

## Review Standard
Query shape should match exact feature needs with minimal waste.

## Strong Signals
- explicit `select` for targeted data
- limited includes
- route-specific query shaping
- reusable query builders where helpful

## Red Flags
- `include` everything patterns
- large nested payloads returned by default
- inconsistent response shapes
- frontend receiving much more data than needed
- unreadable query nesting

---

# 12. Read Operations and Data Access Structure

Review how reads are organized:

- Is read logic centralized or at least consistent?
- Are repeated queries abstracted when helpful?
- Is domain-specific read logic easy to find?
- Are query helpers typed clearly?
- Is the code separating DB access from UI concerns?

## Review Standard
Read paths should be easy to reason about and safe to evolve.

## Strong Signals
- clear service/repository/query modules where useful
- reusable typed query helpers
- feature-local data access when appropriate

## Red Flags
- Prisma reads scattered across random UI files
- same query duplicated many times
- DB access hidden inside presentation components
- read logic tightly coupled to one page only when reused elsewhere

---

# 13. Mutation Safety and Write Path Design

Review create, update, delete flows:

- Are writes validated before execution?
- Are partial updates handled safely?
- Are write payloads mapped intentionally?
- Are dangerous deletes controlled?
- Are relation updates explicit and understandable?

## Review Standard
Write paths must protect data integrity and business correctness.

## Strong Signals
- explicit input mapping
- controlled field updates
- safe delete/soft-delete patterns where needed
- domain-aware mutation functions

## Red Flags
- blind spreading of request bodies into Prisma create/update
- accidental field overwrite risk
- weak delete protections
- unclear nested writes
- no control over relation mutation side effects

---

# 14. Transactions and Multi-Step Consistency

Review multi-step operations:

- Are transactions used when multiple writes must succeed together?
- Is rollback behavior considered?
- Are race conditions possible?
- Are balance, inventory, status, or relational updates protected?
- Is the transaction scope minimal but sufficient?

## Review Standard
Critical multi-step business operations must be atomic when needed.

## Strong Signals
- transactions around dependent writes
- clear ordering of mutation steps
- safe handling of business invariants

## Red Flags
- multi-step writes without transaction safety
- partial completion possible in critical flows
- concurrent updates risking inconsistent states
- no thought given to atomicity in financial/order/inventory logic

---

# 15. Deletion Strategy and Data Lifecycle

Review how records are removed or retired:

- Is hard delete appropriate here?
- Should soft delete be used instead?
- Are archived states modeled clearly?
- Are dependent records considered?
- Is lifecycle behavior aligned with product and audit needs?

## Review Standard
Deletion strategy should match product reality, compliance needs, and operational recoverability.

## Strong Signals
- clear lifecycle choices
- archived/soft-deleted patterns where justified
- destructive actions intentionally limited

## Red Flags
- hard delete used casually on important records
- dangling related records
- restore needs ignored
- frontend assumes deleted means archived while DB truly removes records

---

# 16. Cascade Behavior and Referential Integrity

Review referential actions carefully:

- Are `onDelete` and related behaviors intentional?
- Will deleting a parent record create dangerous side effects?
- Are orphan records possible?
- Is cascade use safe and understandable?
- Does the behavior match product expectations?

## Review Standard
Referential actions must be explicit and impact-aware.

## Strong Signals
- careful cascade usage
- intentional restriction where data loss would be dangerous
- lifecycle-aware parent-child handling

## Red Flags
- cascades added casually
- orphaned children possible
- destructive chain reactions not considered
- behavior differs from what UI and business logic expect

---

# 17. Migration Safety

Review schema changes from a production perspective:

- Does the migration preserve existing data safely?
- Are breaking changes acknowledged?
- Are required new fields introduced safely?
- Are enum changes impact-aware?
- Is data backfill needed?
- Is migration order safe for production deployment?

## Review Standard
Schema changes must be safe for live systems, not just local development.

## Strong Signals
- additive migration strategy where possible
- backfill plans for new required fields
- careful enum evolution
- explicit awareness of production drift risk

## Red Flags
- adding required fields without migration path
- destructive column drops without impact review
- enum removal without data cleanup plan
- migration assumptions based only on local DB state

---

# 18. Prisma Client Usage Quality

Review Prisma client usage in code:

- Is Prisma client instantiated safely?
- Is the singleton pattern correct for the environment?
- Is connection handling appropriate?
- Are queries grouped and reused sensibly?
- Are errors caught where needed?

## Review Standard
Prisma client usage should be stable and environment-aware.

## Strong Signals
- safe singleton usage in Next.js
- consistent import path
- controlled query access
- explicit error boundaries where helpful

## Red Flags
- multiple uncontrolled client instances
- client setup duplicated
- DB access patterns that are hard to audit
- client misconfiguration hidden across many files

---

# 19. Backend and Frontend Contract Alignment

Review whether schema and app behavior match:

- Do frontend forms match required schema fields?
- Do backend payloads reflect actual Prisma constraints?
- Are enum values aligned across layers?
- Does the UI assume fields or relations that may be null?
- Are API responses shaped for actual UI needs?

## Review Standard
The app must not rely on assumptions the schema does not guarantee.

## Strong Signals
- clear field contract alignment
- nullable handling reflected in UI
- response shapes consistent with feature needs
- enum mapping handled safely

## Red Flags
- UI assumes relation always exists while schema allows null
- form omits required fields
- backend response shape drifts from schema logic
- duplicated enum definitions drifting across layers

---

# 20. Performance Awareness in Prisma Usage

Review performance-sensitive patterns:

- Are list queries paginated where needed?
- Are large datasets loaded carefully?
- Are query filters intentional?
- Are sorting patterns index-aware?
- Are N+1-like repeated query patterns avoided where possible?

## Review Standard
Prisma usage should support scale without obvious waste.

## Strong Signals
- pagination in large lists
- select/include discipline
- intentional filters and sorting
- grouped queries where appropriate

## Red Flags
- loading entire datasets casually
- repeated queries inside loops when avoidable
- no pagination on large admin lists
- expensive includes for simple views
- response size ignored entirely

---

# 21. Security and Sensitive Data Awareness

Review DB-facing safety:

- Are sensitive fields protected from accidental exposure?
- Are admin-only or private fields filtered appropriately?
- Are raw queries avoided unless necessary and safe?
- Are write operations validated and authorized?
- Is user input handled safely before hitting Prisma?

## Review Standard
Schema safety and query safety must support secure application behavior.

## Strong Signals
- careful field exposure
- controlled admin-only access
- minimal raw SQL use
- validated write paths

## Red Flags
- sensitive fields returned unnecessarily
- trusting frontend-only authorization
- raw query usage without strong reason
- broad record exposure to the wrong layer

---

# 22. Long-Term Maintainability

Review whether the Prisma layer will stay manageable as the app grows:

- Is the schema understandable after several months?
- Can a new engineer extend it safely?
- Are naming and relations scalable?
- Are migrations likely to become fragile?
- Is business logic too tightly coupled to current schema shortcuts?

## Review Standard
A good Prisma layer should remain stable and understandable under feature growth.

## Strong Signals
- clear schema language
- predictable migration patterns
- controlled complexity
- domain concepts represented cleanly

## Red Flags
- schema becoming a dumping ground
- inconsistent naming across domains
- fragile relation chains
- every new feature requiring awkward workarounds
- short-term hacks becoming permanent structure

---

# Scoring Framework

Use this after reviewing the Prisma layer.

## 5 — Excellent
Clear domain model, safe constraints, strong query discipline, migration-aware, production-ready.

## 4 — Strong
Good overall structure with a few issues, but stable and maintainable.

## 3 — Average
Works, but has several modeling, query, or migration risks that should be improved.

## 2 — Weak
Noticeable integrity, maintainability, or alignment issues that increase production risk.

## 1 — Poor
Fragile schema, unsafe writes, weak constraints, and high risk of drift or regressions.

---

# Review Output Template

When reviewing Prisma, use this format:

## Context Understanding
Summarize the product domain and where Prisma fits in the architecture.

## Schema Summary
Explain the current schema direction and main modeling patterns.

## Strengths
- ...
- ...
- ...

## Main Schema Problems
- ...
- ...
- ...

## Query and Mutation Risks
- ...
- ...
- ...

## Migration Risks
- ...
- ...
- ...

## Priority Fixes
1. ...
2. ...
3. ...

## Recommended Direction
Explain the safest and most maintainable path forward.

## Final Score
Schema Design: X/5  
Data Integrity: X/5  
Query Quality: X/5  
Migration Safety: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague feedback such as:
- improve the schema
- optimize Prisma usage
- clean up the models
- use better relations

Instead, always state:
- what is wrong
- where it is wrong
- why it matters
- what should change
- why that solution is safest for a production system