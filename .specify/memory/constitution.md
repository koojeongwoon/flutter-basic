# Flutter Basic Constitution

## Core Principles

### I. Requirement-First
Every user-visible behavior starts from an approved specification. Implementation must not silently add scope or reinterpret unresolved requirements.

### II. Simple Flutter Architecture
Use Flutter and Dart with the smallest maintainable structure. Keep presentation, application logic, and external data access separable; do not introduce frameworks without a demonstrated need.

### III. Testable Behavior
Business rules and state transitions require automated tests. Important user flows require widget or integration coverage appropriate to their risk.

### IV. Accessible, Consistent UI
Use Material 3 conventions, semantic labels, readable contrast, and responsive layouts. Reuse design tokens instead of scattering visual constants.

### V. Secure Defaults
Do not commit secrets. Validate external input, minimize permissions, and avoid logging credentials or sensitive user data.

## Technical Constraints

- Flutter stable channel and null-safe Dart.
- Dependencies must be pinned through `pubspec.lock` once application code exists.
- Platform-specific behavior must be isolated and documented.
- The canonical feature specifications live under `specs/`.

## Development Workflow

Specifications are reviewed before implementation. Changes should be small, testable, and submitted through pull requests. CI must pass formatting, static analysis, and relevant tests before merge.

## Governance

This constitution governs generated specifications and implementation plans. Amendments require an explicit review describing the reason and compatibility impact.

**Version**: 1.0.0 | **Ratified**: 2026-08-09 | **Last Amended**: 2026-08-09
