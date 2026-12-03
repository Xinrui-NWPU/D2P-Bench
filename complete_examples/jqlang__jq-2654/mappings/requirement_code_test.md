# Requirement–code–test mapping

| Requirement | Rollback source | Public test | Observable criterion |
| --- | --- | --- | --- |
| A JSON parse error must be distinguishable from a valid run that produces no output. | `source_snapshot/src/main.c`, parse-error branch in `main` | `source_snapshot/tests/shtest`; regression hunk in `evaluator/test.patch` | Invalid JSON exits with the parse-error status; the no-result status remains unchanged. |
| Existing successful and streaming paths must remain compatible. | `source_snapshot/src/main.c` | Existing `tests/shtest` checks plus the regression patch | The jq build and shell test suite complete successfully. |

## Rollback versus reference solution

The rollback snapshot contains the original parse-error status assignment. The
public test patch adds a shell assertion for malformed JSON and adjusts an
existing stream-parser assertion to accept its expected nonzero status. The
reference patch changes only the parse-error status path in `src/main.c` and
leaves the no-result path unchanged. Thus the test distinguishes rollback
behavior from the reference behavior through the process exit code.
