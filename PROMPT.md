Create a deterministic Vitest test suite for the target module:
1. Cover core happy paths, boundary values, malformed inputs, and error/rejection paths.
2. Use isolated temporary directories/fixtures with clean teardown (`afterEach`).
3. Run `npx vitest run` on the new test file and confirm 100% pass rate.
