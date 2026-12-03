# Design Document

## 1. Requirements Analysis

With `--exit-status`, jq uses exit code 4 for both “no valid result” and invalid
JSON input. These are different outcomes for a caller: one is a valid execution
with no result, while the other is a parse failure.

Requirements:
- retain code 4 for no-result execution;
- assign a distinct existing status to JSON parse errors;
- keep other jq exit paths unchanged;
- cover the behavior in `tests/shtest`.

## 2. System Architecture

```mermaid
graph TD
    A[Input stream] --> B[jq main loop]
    B --> C[Parser]
    B --> D[Result status]
    C --> E[Process exit code]
    D --> E
```

The main decision point is `src/main.c`, where parser and result states become
the process status returned to the shell.

## 3. Module Design

Inspect the parse-error branch in `main` and the path for a successful run with
no output. The capability gap is that two semantic states share one status,
preventing scripts from selecting an appropriate recovery path.

## 4. Interface Definition

The command-line interface is unchanged. Only the state-to-status mapping is
refined:

```text
input -> parse/result handling -> status variable -> process exit status
```

Mappings for valid output and no-result execution remain compatible.

## 5. Data Structures

The relevant state is the return-code variable in `src/main.c` and jq's
existing exit-status constants. No new public data structure is required.

## 6. Verification Plan

Run a no-result filter and malformed JSON with `--exit-status`, verify that the
statuses differ, and exercise successful output and other errors through
`tests/shtest`.

## 7. Risks and Considerations

Exit codes are an external scripting contract. Limit the change to the
parse-error path and test every other exit path for regression.
