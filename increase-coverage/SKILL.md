---
name: increase-coverage
description: Use when increasing unit test coverage for a specific source file, when coverage reports show uncovered statements, functions, or branches, or when asked to "cover X file with tests" or "reach 100% coverage on X"
---

# Increase Unit Test Coverage for a Target File

## Overview

Systematic process to bring a target file to 100% statement, function, and branch coverage by reading the coverage JSON report, identifying gaps, and writing minimal tests.

## Input

The user tells you which file to work on. That file is your target. All work is scoped to that file only.

Instead of reading the full target file, read only the specific line ranges identified from the coverage report. For each gap, read 20-30 lines of surrounding context to understand the function signature and caller patterns. Do not open or read the full file at any point.

---

## Before You Start

Read project-level guidelines if they exist:

- `AGENTS.md` (or `CLAUDE.md`, `GEMINI.md`) at the project root
- Test README or conventions file (e.g., `tests/unit/README.md`, `tests/README.md`)

If neither exists, follow standard conventions for the project's test framework. Do not write a single line of test code before reading applicable guidelines.

---

## Step 1 — Run tests and generate the coverage report

Run the project's test command with coverage enabled.

If the project uses Vitest:
```
npm run test:unit -- --coverage
```

Or run for the target file only to speed things up:
```
npm run test:unit -- tests/unit/path/to/target.test.js --coverage
```

Ensure coverage reporters include both `text` and `json`:
```json
"coverageReporters": ["text", "json"]
```

The `text` report prints a terminal summary. The `json` reporter writes `coverage/coverage-final.json` to disk. Both are used in the next step.

---

## Step 2 — Identify uncovered code in the target file

A gap is any statement, function, or branch arm whose hit count is zero in `coverage-final.json`.

Read `coverage/coverage-final.json` and find the entry for the target file. Extract every gap:

**Uncovered statements** — from `s` (execution counts) and `statementMap` (source locations). Any statement with count `0` is uncovered.

**Uncovered functions** — from `f` and `fnMap`. Any function with count `0` was never called.

**Uncovered branches** — from `b` and `branchMap`. Each `b` entry is an array of hit counts, one per arm. An arm with count `0` was never taken. Cross-reference with `branchMap` to get:
- Branch type (`if`, `switch`, `ternary`, `logical`)
- Exact source location of the uncovered arm

**Uncovered lines** — from `l` (line hit counts). Use as a sanity check; prefer statement and branch data for precision.

If the target file has no zeros, stop and report that no work is needed. Ignore all other files.

---

## Step 3 — Analyse each gap

For each uncovered statement, function, or branch arm, read the target file at the reported location and determine:

1. **What the code does** — function body, `if`/`else` branch, `switch` case, ternary arm, logical short-circuit, error handler, guard clause, etc.
2. **Why it is not covered** — what condition or input would reach this code.
3. **What the minimal trigger is** — smallest input or state change to reach this location.
4. **What the expected outcome is** — return value, thrown error, side effect, or state change to assert on.
5. **What needs to be mocked or stubbed** — external dependencies, I/O, time-dependent calls. For complex mock chains (query builders, callback-based APIs), sketch the mock structure before writing the test.

If a location is unreachable by design (always-false condition, permanently disabled code path), mark it as possible dead code and move on. Do not write a test for it.

---

## Step 4 — Plan the minimal set of tests

Produce a plain-text plan before writing code. For each gap:

- Type of gap (statement / function / branch arm) and its location (line, column).
- One-sentence description of what the test does.
- Arrange / act / assert steps in plain language.
- Any mocks or stubs required.

Rules to keep the plan minimal:
- One test case can cover multiple related uncovered locations in the same logical path.
- Multiple gaps can be covered by a single parameterised or table-driven test.
- Never propose a test that duplicates an existing one.

---

## Step 5 — Write the tests

Implement the tests from your plan, following the project's test conventions exactly. Add new tests to the existing test file for the target file.

When test files are split by concern, write each test in the appropriate file based on existing organization.

Do not delete or modify any existing test.

---

## Step 6 — Verify

Run the tests and coverage report again. Read `coverage/coverage-final.json` for the target file and confirm all statement, function, branch, and line counts are non-zero.

If any zeros remain, return to Step 3 for those locations and repeat. Some private/internal functions may be unreachable through the exported API — mark these as dead code and report them rather than attempting to force coverage.

---

## Rules

- Read project guidelines before producing any output.
- Work only on the target file and its corresponding test file. Do not touch any other file.
- Never modify source files — only test files.
- Every test must be traceable to a specific location in `coverage-final.json`.
- If you cannot determine the expected outcome without ambiguity, note it and skip rather than guess.
- The goal is the fewest new tests that bring all counts to non-zero.
- If the gap count exceeds 15, implement only the first 10 ordered by line number, then verify. Report: remaining gap count, their line numbers, and a note to re-run the skill to continue.

## Quick Reference

| Step | Action | Key Output |
|------|--------|------------|
| 1 | Run coverage | `coverage/coverage-final.json` |
| 2 | Extract gaps | List of uncovered locations |
| 3 | Analyse gaps | Minimal triggers + expected outcomes |
| 4 | Plan tests | Plain-text arrange/act/assert |
| 5 | Write tests | Test code in existing test file |
| 6 | Verify | Re-run coverage, confirm non-zero |

## Common Mistakes

- Reading the full target file instead of ranged reads from the coverage report
- Writing tests that duplicate existing coverage
- Modifying source files instead of test files
- Forgetting to mock external dependencies
- Guessing expected outcomes instead of skipping ambiguous cases
