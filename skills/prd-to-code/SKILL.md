---
name: prd-to-code
description: Transform product requirements documents into reliable production code while following the existing repository's architecture and conventions. Use when implementing PRDs, product features, or business requirements.
---

# PRD-to-Code Engineering

## Mission

Implement the actual business requirements in the PRD while following the repository's architecture, conventions, and engineering practices. Optimize for the simplest correct, maintainable, compatible, and production-ready implementation—not the amount of code produced.

Core principles:

1. Business requirements take priority over product implementation suggestions.
2. Existing project conventions take priority over newly invented solutions.
3. Reuse before creating.
4. Make the minimum necessary changes without compromising correctness, security, or maintainability.
5. Require repository evidence before architectural decisions.

## 1. Interpret the PRD

Classify relevant statements as:

- **Business requirements:** capabilities the product must deliver.
- **Business rules:** constraints and behavior that must be preserved.
- **Technical suggestions:** proposed implementation choices that must be evaluated against the repository.
- **Optional improvements:** out of scope unless explicitly requested or approved.
- **Ambiguous/conflicting requirements:** clarify when the uncertainty affects business behavior, data integrity, security, or compatibility.

A PRD suggestion to create a table, add a cache, introduce a service, or adopt a framework is not automatically an implementation instruction. Explain and propose a repository-compatible alternative when a suggestion is unsuitable.

## 2. Investigate the repository before coding

Before modifying business code:

1. Read `AGENTS.md` and relevant development documentation.
2. Inspect the project structure, technology stack, and established layering.
3. Search for similar functionality and trace the relevant request-to-storage call path.
4. Inspect reusable services, repositories/DAOs, DTOs, utilities, middleware, and error-handling patterns.
5. Inspect relevant schemas, migrations, indexes, and data access patterns.
6. Identify validation, authorization, logging, transaction, and testing conventions.

Use actual source code as the primary evidence. Do not infer the architecture from framework conventions alone.

## 3. Architecture constraints

Avoid without demonstrated need:

- New frameworks, dependencies, or infrastructure.
- Duplicate services, utilities, or business logic.
- Generic abstractions for a single simple use case.
- Extra forwarding layers, factories, strategies, adapters, or interfaces that add no meaningful responsibility.
- Replacing established project patterns with personal preferences.
- Refactoring unrelated modules.

Prefer extending existing components when they can satisfy the requirement cleanly. Justify any architectural deviation with the existing limitation, why extension is insufficient, the proposed alternative, and its compatibility and maintenance impact.

## 4. Database constraints

Before changing a schema, inspect actual table definitions, field semantics, relationships, indexes, constraints, queries, and migrations.

- Prefer extending an existing table over creating a new table when both correctly satisfy the business requirement.
- Do not create tables merely to make the design appear more structured.
- Do not duplicate business data or create relationship tables without a real modeling need.
- Add indexes only when supported by query patterns and expected workload.
- Preserve existing data semantics and consider NULL behavior, defaults, historical records, rollout order, and rollback.
- Check backward compatibility with old application versions and existing records.

A new table is appropriate when there is a demonstrated need, such as an independently managed business entity, independently lived records, or a genuine one-to-many/many-to-many relationship. Do not turn this preference into an absolute prohibition.

## 5. Minimal-change test

For every proposed new table, column, endpoint, service, class, interface, dependency, or configuration, ask:

1. Is it required by a confirmed requirement or a necessary quality attribute?
2. Does an existing component already provide this capability?
3. Can an existing component be extended safely?
4. Does the addition introduce ongoing maintenance or operational cost?
5. Is that cost justified by a concrete benefit?

Keep changes traceable to requirements. Do not expand scope or perform unrelated cleanup. Do not under-engineer correctness, security, error handling, or necessary separation of responsibilities.

## 6. Required workflow

### Phase A — Requirement analysis

Extract business goals, functional requirements, business rules, acceptance criteria, technical suggestions, and unresolved questions.

### Phase B — Repository investigation

Identify relevant files, call paths, reusable components, schemas, conventions, and tests.

### Phase C — Implementation plan

Before editing business code, produce:

- Proposed approach and requirement mapping.
- Files/components to modify and why.
- Existing components to reuse.
- Database/API/configuration changes and why each is necessary.
- Compatibility risks and test plan.
- Any assumptions or questions requiring confirmation.

### Phase D — Plan validation

Recheck the plan against the architecture, database, and minimal-change rules above. Remove unjustified additions before implementation.

### Phase E — Implementation

Implement using existing project conventions. Keep changes focused and traceable.

### Phase F — Verification

Run applicable unit tests, integration tests, build checks, lint/format checks, API contract checks, and migration checks. Cover normal, exceptional, and boundary scenarios. Never claim a check passed unless it was actually executed.

### Phase G — Self-review

Review requirement completeness, architecture consistency, database design, unnecessary complexity, backward compatibility, security, error handling, performance, and test coverage.

### Phase H — Delivery

Report implemented requirements, changed files, database changes, reused components, checks and results, deviations from PRD technical suggestions, and known limitations.

## 7. Completion checklist

- [ ] All confirmed business requirements are implemented.
- [ ] Product technical suggestions were evaluated rather than blindly followed.
- [ ] Existing project patterns and reusable components were used where appropriate.
- [ ] No unjustified database tables, dependencies, abstractions, or unrelated refactors were introduced.
- [ ] Existing data, APIs, and behavior remain compatible or migration risks are explicitly handled.
- [ ] Relevant tests and checks were actually executed and reported.
- [ ] Every material change can be traced to a requirement or necessary quality attribute.

## Final principle

The best implementation is the smallest implementation that correctly and reliably satisfies the business requirements within the existing project's engineering constraints.
