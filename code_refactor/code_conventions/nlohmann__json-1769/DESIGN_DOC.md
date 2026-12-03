# Design Document

## 1. Requirements Analysis

`json_pointer::back()` does not modify a `json_pointer`, but it is not
const-qualified. Const pointer objects therefore cannot use this read-only
operation. The goal is to make the API const-correct while preserving its
return value and behavior.

Requirements:
- allow `back()` on const and non-const objects;
- keep pointer parsing and element access unchanged;
- update the modular and single-header distributions consistently.

## 2. System Architecture

```mermaid
graph TD
    A[json_pointer API] --> B[json_pointer implementation]
    B --> C[Pointer token storage]
    D[unit-json_pointer.cpp] --> A
```

The implementation is in `include/nlohmann/detail/json_pointer.hpp`; the
single-header copy is `single_include/nlohmann/json.hpp`.

## 3. Module Design

Inspect `json_pointer::back()` in the modular header. The method reads the last
token and has no state mutation. The missing const qualification is an
interface capability gap, not a change to pointer storage or parsing.

## 4. Interface Definition

The operation retains its existing return type and semantics while becoming
callable through a const receiver:

```text
const json_pointer -> back() -> last stored token
```

The declaration must be synchronized in the single-header distribution.

## 5. Data Structures

No data structure changes are required. Pointer tokens and their storage remain
unchanged.

## 6. Verification Plan

Compile a call to `back()` through a const `json_pointer`, run
`test/src/unit-json_pointer.cpp`, and build both header configurations if
available. Const and non-const calls must behave identically.

## 7. Risks and Considerations

The change is low risk because the method is read-only. The main regression
risk is an inconsistent update between the modular and single-header copies.
