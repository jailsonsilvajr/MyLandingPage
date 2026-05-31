<!--
Sync Impact Report:
- Version change: N/A → 1.0.0 (initial ratification)
- Added sections: Core Principles (I–V), Technology Stack, Development Workflow, Governance
- Modified principles: N/A (first version)
- Removed sections: N/A (first version)
- Templates requiring updates:
  - .specify/templates/plan-template.md ✅ reviewed (constitution check gate aligned)
  - .specify/templates/spec-template.md ✅ reviewed (no updates required)
  - .specify/templates/tasks-template.md ✅ reviewed (test tasks align with TDD/TDD principle)
- Deferred TODOs: none
-->

# MyLandingPage Constitution

## Core Principles

### I. Hexagonal Architecture (NON-NEGOTIABLE)

The application MUST be structured using Hexagonal Architecture (Ports & Adapters):

- **Domain** (core): entities, value objects, and domain logic; MUST have zero
  dependencies on infrastructure or frameworks.
- **Application** (use cases): ports (interfaces) and application services;
  orchestrates domain objects via input/output ports.
- **Infrastructure** (adapters): EF Core repositories, controllers, external
  services; depends only on Application ports — never on Domain internals.
- Cross-layer dependency violations MUST be rejected at code review.

**Rationale**: Decouples domain logic from infrastructure, enabling independent
testability, swappable adapters (e.g., SQLite ↔ PostgreSQL), and long-term
maintainability.

### II. Test-First / TDD (NON-NEGOTIABLE)

All production code MUST be preceded by a failing test (Red → Green → Refactor):

- Minimum **80% line and branch coverage** across the solution; the CI build
  MUST fail below this threshold.
- Unit tests for repository adapters MUST use **SQLite InMemory** via EF Core —
  mocking `DbContext` directly is forbidden.
- Integration tests MUST cover at least one full use-case flow per user story.
- Tests MUST be written and reviewed **before** implementation begins.

**Rationale**: Enforces correctness by design, provides a living specification,
and prevents regression.

### III. Clean Code

All code MUST conform to Clean Code principles:

- Functions and methods MUST do one thing (Single Responsibility Principle).
- Names MUST be intention-revealing; abbreviations and cryptic identifiers are
  rejected.
- Methods MUST NOT exceed 20 lines; classes MUST NOT exceed 200 lines
  (exceptions require a documented justification in the PR).
- SOLID principles MUST be applied; prefer composition over inheritance.
- Magic numbers and strings MUST be replaced with named constants or
  configuration values.

**Rationale**: Readable code reduces maintenance cost and lowers onboarding
friction.

### IV. EF Core + Migration Discipline

All persistence MUST go through **Entity Framework Core**:

- **Development / Production**: SQLite file-based database.
- **Test environment**: SQLite InMemory provider (`UseSqlite("DataSource=:memory:")`).
- Every schema change MUST be accompanied by an EF Core migration
  (`dotnet ef migrations add <Name>`); manual SQL alterations are forbidden.
- Migrations MUST be reviewed and committed in the same PR as the feature code.
- `DbContext` MUST be registered as **Scoped**; Singleton registration is forbidden.

**Rationale**: Migrations provide an auditable, version-controlled schema
history; InMemory SQLite guarantees fast, hermetic tests without mocking.

### V. Simplicity (YAGNI + KISS)

Implementation MUST start with the simplest solution satisfying the acceptance
criteria:

- No speculative abstractions — additional infrastructure is introduced only
  when a second concrete use case demands it.
- Every non-trivial abstraction MUST be justified in the PR description.
- Duplication is preferable to premature abstraction during early iterations.

**Rationale**: Premature complexity is a leading cause of maintenance burden;
simplicity preserves optionality.

## Technology Stack

- **Runtime**: .NET 10.0
- **Framework**: ASP.NET Core / Blazor Server (Blazor Web App)
- **ORM**: Entity Framework Core (latest stable for .NET 10.0)
- **Database**: SQLite — file-based for dev/prod; `:memory:` for tests
- **Test Framework**: xUnit + FluentAssertions + Coverlet
- **Coverage Gate**: `dotnet test --collect:"XPlat Code Coverage"` — threshold ≥ 80% enforced in CI
- **Language**: C# 13+ with `<Nullable>enable</Nullable>` enforced project-wide
- **Architecture Pattern**: Hexagonal (Ports & Adapters)

## Development Workflow

1. **Spec**: Feature specification written and approved before any code is written.
2. **Test-First**: Tests written (RED) and approved by user before implementation.
3. **Implement**: Production code written until tests pass (GREEN).
4. **Refactor**: Code improved without breaking tests; coverage threshold verified.
5. **Migration**: If schema changes required, run `dotnet ef migrations add <MigrationName>`
   and commit the migration file alongside the feature code.
6. **Review**: PR MUST pass all blocking quality gates before merge.

**Blocking Quality Gates**:

- Coverage < 80% → build fails; PR is blocked.
- Architecture layer violation detected → PR blocked.
- EF Core migration missing for a schema change → PR blocked.
- Clean Code violations identified in review → MUST be resolved before merge.

## Governance

This constitution supersedes all other development practices and informal
conventions.

- **Amendments**: Any change requires a PR updating `.specify/memory/constitution.md`,
  bumping `CONSTITUTION_VERSION` per semver rules, and approval from at least
  one project maintainer.
- **Versioning policy**:
  - MAJOR — backward-incompatible principle removal or redefinition.
  - MINOR — new principle or section added, or materially expanded guidance.
  - PATCH — clarifications, wording refinements, typo fixes.
- **Compliance review**: Every PR MUST include a "Constitution Check" section
  in its description referencing applicable principles.
- **Conflict resolution**: If a task or requirement conflicts with a principle,
  the principle prevails unless an approved amendment precedes the task.

**Version**: 1.0.0 | **Ratified**: 2026-05-31 | **Last Amended**: 2026-05-31
