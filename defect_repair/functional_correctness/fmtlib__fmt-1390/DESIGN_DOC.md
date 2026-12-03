# Design Document

## 1. Requirements Analysis

fmt converts UTF-8 input to UTF-16 on Windows through `utf8_to_utf16` in
`include/fmt/format-inl.h`. A buffer ending in an incomplete multibyte sequence
must not be treated as valid input. The task addresses truncated sequences and
malformed bytes while preserving valid conversion.

Requirements:
- detect incomplete 2-, 3-, and 4-byte sequences at the boundary;
- report malformed UTF-8 through existing error behavior;
- preserve valid ASCII and multibyte conversion;
- keep `fmt::string_view` and UTF-16 accessors unchanged.

## 2. System Architecture

```mermaid
graph TD
    A[fmt::string_view] --> B[utf8_to_utf16]
    B --> C[utf8_decode]
    C --> D[UTF-16 buffer]
    E[test/format-test.cc] --> B
```

## 3. Module Design

The primary location is the conversion loop in `include/fmt/format-inl.h`.
It decodes complete groups and handles the remaining tail. The capability gap
is boundary validation: decoder padding must not make incomplete input appear
complete.

## 4. Interface Definition

The constructor accepts `fmt::string_view` and builds the converted buffer.
Callers read it through `wstring_view`, `size()`, `c_str()`, or `str()`:

```text
string_view -> utf8_decode -> validation/error -> UTF-16 result
```

## 5. Data Structures

`utf8_decode` maintains a code point output and an error flag while advancing an
input pointer. Tail length determines whether a sequence is complete.

## 6. Verification Plan

Test `test/format-test.cc` with valid UTF-8, truncated sequences at each
boundary, isolated continuation bytes, and ASCII. Valid input must convert
normally and malformed input must follow the existing error contract.

## 7. Risks and Considerations

Tail handling is sensitive to decoder progress and temporary-buffer state.
Exercise one-, two-, and three-byte remnants and run the complete formatting
suite.
