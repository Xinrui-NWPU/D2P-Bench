# Design Document

## 1. Requirements Analysis

Zstandard exposes two parameter APIs. `ZSTD_CCtx_setParameter()` and
`ZSTD_CCtx_getParameter()` operate on `ZSTD_CCtx`, while the corresponding
parameter-set object is named `ZSTD_CCtx_params`. The function family for the
latter must follow the same type-to-prefix naming convention.

Requirements:
- use `ZSTD_CCtxParams_setParameter()` and `ZSTD_CCtxParams_getParameter()`;
- update declarations, definitions, call sites, and documentation references;
- preserve parameter semantics, signatures, and behavior.

## 2. System Architecture

```mermaid
graph TD
    A[Public API: lib/zstd.h] --> B[Compression implementation]
    B --> C[Multithreaded compression]
    B --> D[Parameter values]
```

Public declarations are in `lib/zstd.h`; implementations are in
`lib/compress/zstd_compress.c`; multithreaded callers are in
`lib/compress/zstdmt_compress.c`.

## 3. Module Design

Inspect the parameter API implementation in `lib/compress/zstd_compress.c`,
the declarations and comments in `lib/zstd.h`, and every reference from
`lib/compress/zstdmt_compress.c`. The capability gap is inconsistent spelling
between the `ZSTD_CCtx_params` type and its functions.

## 4. Interface Definition

The public interfaces retain their existing argument and return types:

```c
size_t ZSTD_CCtxParams_setParameter(ZSTD_CCtx_params* cctxParams,
                                    ZSTD_cParameter param, int value);
size_t ZSTD_CCtxParams_getParameter(const ZSTD_CCtx_params* cctxParams,
                                    ZSTD_cParameter param, int* value);
```

Only symbol spelling and references are in scope.

## 5. Data Structures

`ZSTD_CCtx_params` remains unchanged. The relevant invariant is that the API
prefix identifies the type it operates on.

## 6. Verification Plan

Search all three affected paths for stale spellings, build the library, and run
the existing parameter and compression tests. Acceptance requires consistent
names at declarations, definitions, calls, and documentation.

## 7. Risks and Considerations

A missed caller can cause a compile or link failure, so repository-wide search
and a complete build are required. Public comments and examples must be checked
with the code. External callers may need the renamed public symbol.
