# Design Document

## 1. Requirements Analysis

fmt provides internal formatting traits, but `has_formatter` is not available
as a public `fmt` symbol. Users therefore cannot perform a simple SFINAE-style
compile-time check without depending on implementation details.

Requirements:
- expose the formattability trait through the public `fmt` namespace;
- preserve compile-time behavior and existing formatting code;
- avoid requiring internal headers or the `detail` namespace.

## 2. System Architecture

```mermaid
graph TD
    A[User type] --> B[fmt::has_formatter]
    B --> C[Formatting implementation]
    D[Formatting tests] --> C
```

The primary implementation is in `include/fmt/core.h`; coverage includes
`test/core-test.cc` and `test/format-test.cc`.

## 3. Module Design

Locate the current `has_formatter` definition and uses in `include/fmt/core.h`.
The capability gap is namespace visibility, not type-detection logic. The
public interface should expose the same trait without incompatible duplication.

## 4. Interface Definition

The intended user-facing form is:

```cpp
fmt::has_formatter<T>
```

Existing internal uses and trait value/type semantics must remain valid.

## 5. Data Structures

`has_formatter` is a compile-time trait. No runtime layout changes are needed;
the relevant concern is its namespace and declaration in the public header.

## 6. Verification Plan

Compile public-header checks for formattable and non-formattable types, run
`test/core-test.cc` and `test/format-test.cc`, and build fmt normally.

## 7. Risks and Considerations

Moving or aliasing a trait can create ambiguity or break internal lookup. Check
both public and internal references and preserve existing compile-time results.
