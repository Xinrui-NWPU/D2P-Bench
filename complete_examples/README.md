# Complete examples

These two packages expose the materials needed to inspect and reproduce a
task end to end. They are intentionally separate from the lightweight
representative examples above.

Each package contains:

- `agent_input/`: the task card and design document shown to an agent;
- `source_snapshot/`: selected files from the exact pre-fix commit;
- `evaluator/`: Docker/build scripts, public test patch, and reference fix;
- `mappings/`: requirement-to-source-to-test correspondence and metadata.
- `agent_input/ISSUE_ONLY.md`: a compact issue-only comparison for the same
  task, showing what the structured document makes explicit.

The reference fix is included here because these are audit examples. It is
inside the evaluator directory and is not part of `agent_input/`.

The evaluator scripts use the project-maintained container workflow. Each
Dockerfile starts from a project-specific base image prepared for the
corresponding repository; the image name can be replaced by the locally built
image used by the evaluator. Each `source_snapshot/` also contains a source
archive made from the recorded base commit. Git submodule contents are not
embedded in a Git archive; the evaluator image supplies the prepared checkout
for execution.
