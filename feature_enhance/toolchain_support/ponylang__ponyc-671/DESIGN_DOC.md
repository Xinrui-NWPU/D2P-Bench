# Design Document

## 1. Requirements Analysis

Pony supports dynamic libraries through `use "lib:xxx"`. The compiler builds
linker arguments in `program_lib_build_args`, including `-L` search paths and
`-l` library names. A library in a non-standard path may be found at link time
but not by the runtime loader. The task adds runtime search-path information
for the platforms that support this convention.

Requirements:
- on Linux and FreeBSD, associate each declared library path with an rpath;
- allow executables to find those libraries without `LD_LIBRARY_PATH`;
- preserve existing macOS and Windows behavior;
- keep the `program_lib_build_args` API and `program_t` layout compatible.

## 2. System Architecture

```mermaid
graph TD
    A[program_lib_build_args] --> B[Library paths and names]
    B --> C[Platform-specific linker arguments]
    C --> D[genexe.c: link_exe]
    D --> E[Executable]
```

Relevant files are `src/libponyc/pkg/program.h`,
`src/libponyc/pkg/program.c`, and `src/libponyc/codegen/genexe.c`.

## 3. Module Design

Inspect the library-path handling in `program_lib_build_args` and the
platform-specific call site in `link_exe`. The capability gap is that compile-
time search paths are not represented in the runtime search path for Linux and
FreeBSD. Platform conditions must keep other systems unchanged.

## 4. Interface Definition

The function continues to collect library paths and names, then passes the
result to the executable linker:

```text
library declarations -> -L/-l arguments -> platform linker command
```

No public signature or `program_t` layout change is required.

## 5. Data Structures

`append_to_args` grows the linker-argument buffer and appends path fragments.
The relevant invariant is that each runtime path corresponds to a user-declared
library path and is quoted consistently with existing path handling.

## 6. Verification Plan

Build a program using a library in a non-standard directory and run it without
`LD_LIBRARY_PATH` on Linux or FreeBSD. Verify that macOS and Windows linker
commands remain unchanged, then run existing compiler and linking tests.

## 7. Risks and Considerations

Use platform guards to prevent rpath flags on unsupported systems. Reuse
existing quoting for paths containing spaces, preserve linker argument order,
and test both successful loading and ordinary builds.
