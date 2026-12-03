# D2P-Bench Representative Examples

This directory contains nine representative examples from D2P-Bench, with
three examples from each major task type:

- Defect Repair: `fmtlib__fmt-1390`, `catchorg__Catch2-2723`,
  `jqlang__jq-2654`;
- Feature Enhance: `simdjson__simdjson-543`, `ponylang__ponyc-671`,
  `fmtlib__fmt-1407`;
- Code Refactor: `nlohmann__json-2352`, `nlohmann__json-1769`,
  `facebook__zstd-1532`.

Each lightweight task includes a task card, a structured design document, and
environment requirements. Two audit-ready complete packages are provided
under `complete_examples/`; unlike the lightweight examples, those packages
also include source snapshots, evaluator scripts, public test patches, and
reference fixes.

The `task_index.csv` file records the task IDs, repositories, difficulty tiers,
and short summaries.
