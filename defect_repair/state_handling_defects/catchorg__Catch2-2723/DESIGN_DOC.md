# Design Document

## 1. Requirements Analysis

Catch2 uses `RunContext` to process assertions. `AssertionInfo` carries a
`resultDisposition` flag controlling whether a failure is reported, continued,
or terminates execution. After exception handling, this state must not leak
into the next assertion.

Requirements:
- reset assertion disposition after every completed path;
- cover normal, failure, and exception paths consistently;
- preserve the public behavior of `REQUIRE`, `CHECK`, and related macros.

## 2. System Architecture

```mermaid
graph TD
    A[REQUIRE/CHECK macro] --> B[AssertionHandler]
    B --> C[RunContext::assertionEnded]
    C --> D[populateReaction]
    C --> E[resetAssertionInfo]
```

Relevant files are `src/catch2/internal/catch_run_context.cpp`,
`src/catch2/catch_assertion_info.hpp`, and
`src/catch2/internal/catch_result_type.hpp`.

## 3. Module Design

Inspect `resetAssertionInfo`, `assertionEnded`, and `populateReaction` in
`catch_run_context.cpp`. The capability gap is incomplete state isolation:
after a disposition-changing assertion, a later assertion can observe stale
metadata.

## 4. Interface Definition

No assertion macro signatures change. The internal flow remains:

```text
assertion macro -> AssertionHandler -> RunContext -> reaction and reset
```

`ResultDisposition` values and meanings remain unchanged.

## 5. Data Structures

`AssertionInfo` and `ResultDisposition` retain their fields and enum values.
The invariant is that per-assertion working state is clean when a new assertion
begins.

## 6. Verification Plan

Trigger a disposition-changing assertion followed by a normal assertion,
exercise `REQUIRE` failure and exception paths, and run Catch2 assertion tests.
Acceptance requires no disposition leakage or reporting regression.

## 7. Risks and Considerations

Resetting too early can remove information needed by reaction handling;
resetting too late permits leakage. Test the exact boundary and run the full
regression suite.
