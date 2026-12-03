# nlohmann/json-2352

This is a complete Code Refactor example. The task replaces a global
`#define private public` test workaround with a scoped test-only access
mechanism while preserving normal encapsulation.

Run the evaluator workflow from this directory with Docker:

```bash
cd evaluator
docker build -t d2p-json-2352 .
docker run --rm d2p-json-2352 bash /home/run.sh
```

`test-run.sh` applies the public test changes to the rollback repository;
`fix-run.sh` applies both tests and the reference fix. The mapping also
documents the structural checks required for this refactoring task.
