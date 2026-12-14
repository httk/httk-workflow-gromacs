# Tests

```
tests/
  conftest.py, data/   shared support (DATA, REPO_ROOT, requires_gmx, ...)
  module/        tests needing only the httk distributions this repository declares
  integration/   tests needing further httk-* distributions
```

Tests may depend only on the httk distributions this repository declares, directly or
through its `dev`/`ci` extras; for *httk-workflow-gromacs* that is itself, *httk-core*
and *httk-workflow*. Tests needing more (*httk-store*, *httk-atomistic*, ...) go in
`tests/integration/` and import those distributions unconditionally, without
`importorskip`. New integration tests of combined modules go in the module they test.

- `make test`: the module tests (`make ci` runs them with the extended profile, as GitHub CI does).
- `make test-integration`: the integration tests; needs the sibling modules installed.
- `make ci-all`: `make ci`, then the integration tests.

`tools/check_test_layout.py` enforces the layout; `make lint` runs it.
