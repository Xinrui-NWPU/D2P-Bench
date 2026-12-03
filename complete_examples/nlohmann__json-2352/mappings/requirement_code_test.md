# Requirement–code–test mapping

| Requirement | Rollback source | Public test | Observable criterion |
| --- | --- | --- | --- |
| Replace the global `#define private public` test workaround with controlled test-only access. | `source_snapshot/include/nlohmann/detail/iterators/iter_impl.hpp`, `primitive_iterator.hpp`, `json_pointer.hpp`, and `macro_scope.hpp` | The 13 `source_snapshot/test/src/unit-*.cpp` files; corresponding changes are in `evaluator/test.patch` | Tests compile with `JSON_TESTS_PRIVATE` and no longer redefine the C++ keyword. |
| Keep normal builds encapsulated and preserve runtime behavior. | Same rollback headers | Full CMake/CTest workflow in `evaluator/run.sh` and `evaluator/test-run.sh` | The complete test suite builds and passes in the benchmark container. |

## Structural verification

This is a refactoring task, so behavior tests alone are insufficient. The
reference patch provides structural evidence: selected access labels use
`JSON_PRIVATE_UNLESS_TESTED`, the macro is defined in `macro_scope.hpp`, and
test files define `JSON_TESTS_PRIVATE` instead of redefining `private`. These
conditions can be checked by repository search or an AST/preprocessor check in
addition to CTest.

## Rollback versus reference solution

The rollback snapshot contains ordinary `private:` labels and tests using the
global preprocessor hack. The reference patch changes those access labels and
test configuration while preserving public APIs and object layout. The test
patch exercises the test build; structural checks verify that a
behavior-preserving patch also satisfies the requested refactoring.
