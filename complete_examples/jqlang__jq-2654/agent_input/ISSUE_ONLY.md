# Issue-only input (comparison)

> Fix exit code on JSON parse error

This PR fixes #2146. The exit code 4, which jq 1.6 emits on invalid input, is
used to indicate no valid result for the `--exit-status` option. It is better
to distinguish no valid result and JSON parse error. Exit code 5 is the
appropriate status given jq's existing exit-code scheme.

This short issue identifies the symptom and desired distinction. The companion
design document makes the state machine, affected source location, unchanged
paths, and verification requirements explicit.
