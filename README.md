# Comprehensive Vitest Unit Test Suite (`unit-test-suite`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-prompts-7c3aed.svg)](https://marketplace.ostrojs.com/prompts/unit-test-suite)
[![Category](https://img.shields.io/badge/Category-testing-f59e0b.svg)](https://marketplace.ostrojs.com/prompts/unit-test-suite)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/prompts/unit-test-suite)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fprompts-1f2937.svg)](https://github.com/OstroCowork/unit-test-suite)

Generates a high-signal Vitest test suite covering happy paths, edge cases, error codes, and isolation.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`prompt.json`](./prompt.json) | Canonical prompt manifest, variables schema, governance fields, and repository metadata |
| [`PROMPT.md`](./PROMPT.md) | Prompt template specifying deterministic Vitest unit test generation |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Variables & Governance

- **Extension Type:** `prompts` (`testing`)
- **Publisher Tier:** `official_optional` · **Audience:** `system_only` · **Removable:** `true`
- **Invocation:** `@prompts:unit-test-suite`

| Variable | Required | Purpose |
| :--- | :--- | :--- |
| `module` | Declared in `variables` | Target module or service to cover with Vitest unit tests |

---

## Structured Prompt Blueprint & Review Criteria (`PROMPT.md`)

1. **Contract & Rejection Coverage**
   - Cover core happy paths, boundary values, malformed inputs, and error/rejection paths.
2. **Fixture Isolation**
   - Use isolated temporary directories and fixtures with deterministic teardown (`afterEach`).
3. **Execution Gate**
   - Run `npx vitest run` on the new test file and confirm 100% pass rate.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/prompts/unit-test-suite](https://marketplace.ostrojs.com/prompts/unit-test-suite)
- **Repository:** [https://github.com/OstroCowork/unit-test-suite](https://github.com/OstroCowork/unit-test-suite)
- **Issues:** [https://github.com/OstroCowork/unit-test-suite/issues](https://github.com/OstroCowork/unit-test-suite/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
