# jqlang/jq-2654

This is a complete Defect Repair example. The task asks an agent to separate
JSON parse errors from the no-result status used by `--exit-status`.

Run the evaluator workflow from this directory with Docker:

```bash
cd evaluator
docker build -t d2p-jq-2654 .
docker run --rm d2p-jq-2654 bash /home/run.sh
```

`test-run.sh` applies the public regression tests to the rollback repository;
`fix-run.sh` applies both tests and the reference fix. The precise base commit
and the requirement mapping are in `mappings/`.
