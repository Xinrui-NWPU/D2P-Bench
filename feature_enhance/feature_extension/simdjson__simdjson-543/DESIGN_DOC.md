# Design Document

## 1. Requirements Analysis

simdjson's `get_corpus()` loads a file into SIMD-aligned, padded
`padded_string`, but its exception-oriented behavior is unavailable to builds
without exceptions. The task is to provide an error-code loading path while
preserving the existing exception API.

Requirements:
- return `simdjson_result<padded_string>` from a file-loading operation;
- report missing files, permission failures, and read errors through
  `error_code`;
- preserve alignment and padding guarantees and `get_corpus()` behavior.

## 2. System Architecture

```mermaid
graph TD
    A[Application] --> B[File loading API]
    B --> C[padded_string storage]
    B --> D[simdjson_result and error_code]
    C --> E[Parser input]
```

Relevant files include `include/simdjson/padded_string.h`,
`include/simdjson/jsonioutil.h`, and `include/simdjson/error.h`.

## 3. Module Design

Inspect `padded_string` constructors and `get_corpus()`. Determine how
allocation, padding, and I/O failures work and how tests load files. The gap is
the lack of a direct exception-free path returning a structured error.

## 4. Interface Definition

Existing callers may continue using `get_corpus()`. The new path maps a file
path to `simdjson_result<padded_string>`:

```text
path -> read file -> aligned padded storage -> value or error_code
```

## 5. Data Structures

`padded_string` owns aligned storage with trailing padding.
`simdjson_result<T>` carries either a value or an `error_code`; existing I/O
errors should be reused.

## 6. Verification Plan

Test successful, missing, unreadable, empty, and failed reads. Build with
`SIMDJSON_EXCEPTIONS` disabled, run the existing tests, and verify that
`get_corpus()` remains compatible.

## 7. Risks and Considerations

Failure paths must release partially allocated storage. Exception and
non-exception APIs should describe equivalent I/O failures consistently; use a
memory checker where available.
