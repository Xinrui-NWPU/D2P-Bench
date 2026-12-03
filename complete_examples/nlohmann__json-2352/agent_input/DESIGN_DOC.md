# Design Document

## 1. Requirements Analysis

The nlohmann/json tests need controlled access to selected implementation
members. Some tests use `#define private public`, which changes every later
`private` declaration and bypasses encapsulation. The goal is a test-only
mechanism that leaves release builds unchanged.

Requirements:
- provide a conditional access macro such as `JSON_PRIVATE_UNLESS_TESTED`;
- expose only marked members when `JSON_TESTS_PRIVATE` is defined;
- preserve ordinary private access in normal builds;
- remove the global preprocessor hack from affected tests.

## 2. System Architecture

```mermaid
graph TD
    A[Test build] --> B[JSON_TESTS_PRIVATE]
    B --> C[Conditional access macro]
    C --> D[Selected library members]
    E[Normal build] --> F[private access remains private]
```

Relevant declarations are in `json.hpp` and `detail/` headers; test uses are
under `test/src/`.

## 3. Module Design

Search library headers for private members that tests actually inspect and test
sources for `#define private public`. The capability gap is the absence of a
scoped, opt-in mechanism for those members.

## 4. Interface Definition

This is an internal test-build interface, not a new user-facing API:

```cpp
class implementation_type {
  JSON_PRIVATE_UNLESS_TESTED
  // selected members used by tests
};
```

The macro expands to ordinary private access unless `JSON_TESTS_PRIVATE` is
enabled.

## 5. Data Structures

No object layout or public data structure changes. The design concerns access
labels and test-build preprocessing only.

## 6. Verification Plan

Build tests with `JSON_TESTS_PRIVATE`, build a normal configuration, and run
the existing nlohmann/json suite. Acceptance requires test compilation without
the global hack and unchanged release access control.

## 7. Risks and Considerations

Marking too many members weakens encapsulation; mark only evidenced test
dependencies. Keep the macro scope local and compile both configurations.
