# Architecture

## Technology baseline

- Flutter stable
- Null-safe Dart
- Material 3
- Android and iOS as the initial targets

## Boundaries

Features should separate widgets, application state, and external data access. Begin with Flutter SDK facilities and introduce third-party state management or routing only when the approved specification demonstrates the need.

Generated specifications define behavior and acceptance criteria. They do not select implementation libraries unless a constraint requires one.
