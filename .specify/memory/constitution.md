<!--
  SYNC IMPACT REPORT
  ==================
  Version change: (none) → 1.0.0
  Bump rationale: MAJOR — Initial ratification of project constitution.

  Modified principles: N/A (first ratification)
  Added sections:
    - I. SOLID & Monorepo Boundaries
    - II. KISS & YAGNI
    - III. Strict TypeScript Discipline
    - IV. JetBrains Platform Safety
    - V. Context-Aware Development Workflow
    - Execution & Tech Stack Rules
    - Development Workflow
    - Governance

  Removed sections: N/A

  Templates requiring updates:
    - .specify/templates/plan-template.md       ✅ updated (Constitution Check now lists all 5 principles)
    - .specify/templates/spec-template.md        ✅ no changes needed (no constitution-specific references)
    - .specify/templates/tasks-template.md       ✅ no changes needed (no constitution-specific references)
    - .specify/templates/commands/*.md           ✅ N/A (no command templates exist)

  Follow-up TODOs: none
-->

# context-kit Constitution

## Core Principles

### I. SOLID & Monorepo Boundaries

- **Single Responsibility**: Applications and extensions MUST remain lightweight.
  Shared business logic, UI components, and types MUST be extracted into
  dedicated, independent `packages/`.
- **Dependency Inversion**: UI and editor layers MUST depend on abstractions.
  Platform-specific APIs (VS Code API, JetBrains OpenAPI, browser APIs) MUST
  be isolated from core business logic.
- **Isolation**: Shared packages MUST NOT import internal application files.
  Workspace dependencies MUST be explicit. Circular dependencies MUST be
  prevented at the build system level.

Rationale: A monorepo with three distinct platforms (web, VS Code, JetBrains)
demands strict boundaries to prevent coupling that would make independent
deployment and testing impossible.

### II. KISS & YAGNI

- Implementations MUST remain simple. Code MUST NOT be prematurely abstracted
  into shared packages until a second application or extension explicitly
  requires it.
- Folder structures MUST be shallow. Functions MUST return early and avoid
  deep nesting.
- Every shared abstraction MUST justify its existence with at least two
  distinct consumers.

Rationale: Premature abstraction across three platforms creates maintenance
burden without proven reuse. Shared code should emerge from demonstrated need,
not anticipated need.

### III. Strict TypeScript Discipline

- Strict TypeScript MUST be enforced. The use of `any` or bypassing type
  checks is strictly forbidden.
- Next.js: Boundaries between Server Components and Client Components MUST be
  clearly defined. State management MUST be localized and pure.
- VS Code Extension: Commands and UI MUST be decoupled from the VS Code API
  module to ensure logic is testable and potentially reusable outside the
  extension host.

Rationale: Type safety is the primary defense against runtime errors across
a monorepo where packages are consumed by multiple platforms. Strictness at
the type level prevents subtle cross-platform incompatibilities.

### IV. JetBrains Platform Safety

- The JetBrains Plugin SDK architecture MUST be strictly adhered to.
- The UI thread MUST NEVER be blocked. Heavy processing, file parsing, and
  network calls MUST be offloaded to background tasks using platform APIs
  (e.g., `ProgressManager`, `ReadAction`, `WriteAction`).
- Plugin lifecycle and threading contracts MUST be respected at all times.

Rationale: Blocking the EDT causes freezes and ANR crashes. The IntelliJ
platform enforces strict threading contracts that, if violated, produce
unrecoverable user-facing failures.

### V. Context-Aware Development Workflow

- Before generating code, the target app or package MUST be explicitly stated
  to ensure the correct language and framework rules are applied.
- Cross-package features MUST outline the architectural flow (Shared Package →
  Platform Implementation → UI/Command) before code is written.
- Files approaching excessive length MUST be proactively split into smaller,
  decoupled modules.

Rationale: Three platforms (TypeScript/React, TypeScript/VS Code, Kotlin/JetBrains)
require explicit context switching. Implicit assumptions about the target
platform are the root cause of misplaced abstractions and API violations.

## Execution & Tech Stack Rules

### TypeScript Context (Next.js, React, VS Code)

- Strict TypeScript is mandatory — no `any`, no type assertion bypasses.
- Next.js Server Components and Client Components MUST have clearly defined
  boundaries. Server-only data MUST NOT leak into client bundles.
- VS Code extension logic MUST be decoupled from the `vscode` module API.
  Business logic MUST be in plain TypeScript modules with no VS Code imports,
  enabling unit testing outside the extension host.

### JetBrains Context (Kotlin/Java)

- Adhere strictly to the JetBrains Plugin SDK architecture.
- Threading rule: never block the UI thread. Offload heavy processing, file
  parsing, or network calls to background tasks via `ProgressManager`,
  `ReadAction`, `WriteAction`, or coroutines as appropriate.
- Respect plugin lifecycle: register disposables, avoid static state, and
  handle project-level scoping correctly.

## Development Workflow

1. **Context Declaration**: Before writing any code, explicitly state which
   app or package is being modified. Apply the corresponding language and
   framework rules.
2. **Architectural Flow**: For cross-package features, outline the flow:
   Shared Package → Platform Implementation → UI/Command. Get alignment
   before writing implementation code.
3. **File Size Discipline**: If a file approaches an inconvenient length,
   propose a split strategy immediately. Prefer small, focused modules over
   large multi-responsibility files.
4. **Early Returns**: Functions MUST return early. Deep nesting is prohibited.
5. **Shallow Structures**: Folder hierarchies MUST remain shallow. Prefer
   flat, discoverable layouts over deeply nested organizational structures.

## Governance

- This constitution supersedes all other development practices and conventions.
- Amendments MUST include: documentation of the change, rationale, and a
  migration plan for existing code that violates the new rule.
- All pull requests and code reviews MUST verify compliance with the principles
  defined herein. Complexity introduced without justification MUST be rejected.
- Version policy: MAJOR for backward-incompatible principle removals or
  redefinitions; MINOR for new principles or materially expanded guidance;
  PATCH for clarifications, wording fixes, or non-semantic refinements.
- Compliance review: Every sprint MUST include a constitution compliance
  check on newly introduced shared packages and cross-platform integrations.
- Runtime development guidance MUST be maintained in `.specify/memory/` and
  aligned with this constitution.

**Version**: 1.0.0 | **Ratified**: 2026-06-08 | **Last Amended**: 2026-06-08
