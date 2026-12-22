---
name: tdd
description: Test-driven development with red-green-refactor loop. Use when building a feature or fixing a bug test-first, or when the user mentions TDD or red-green-refactor.
---

# Test-Driven Development (TDD)

**Red before green.** Write the test first and watch it fail for the reason you expect; a test you never saw fail proves nothing. When the code already exists, write the test, then break the code to confirm the test catches it.

**When no honest test is cheap** — it would need a broad harness, brittle mocks, or production-only state — say so and use the closest executable check instead: a repro script, or a command and its output. Prefer no new test over a bad one.

## Philosophy

**Core principle:** Tests should verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't.

## One Slice at a Time

Write one test, make it pass, then write the next. Each test uses what the previous cycle taught you. Unit tests written in bulk before the code test imagined behavior: they pin the shape of data structures and signatures, pass when behavior breaks, and fail when it is fine.

Acceptance tests are the exception. A small set that checks the finished behavior from the outside can come first, as the definition of done. Show it to the user before implementing, unless a plan already settled it.

## Workflow

### 1. Planning

**Align with existing domain language.** Use the project's domain glossary and naming conventions so test names and interface vocabulary match the project's language; respect any design docs or ADRs (e.g. in `docs/design/`) governing the area you're touching. Consistent terms across tests and code make tests read as specifications.

Before writing code, identify the **seams** — the public boundaries tests observe — and list the requested behaviors to test, prioritizing critical paths and complex logic. Give each seam a one-line note on what breaks it catches and what it misses, so the seam choice is a visible tradeoff, not a default.

- **Established scope:** A clear user request and existing interfaces, or a plan brief's Data structures and Verification sections, supply the seams and behaviors. Proceed without another approval round.
- **Unresolved direction:** If the request and code leave materially different interface or behavior choices open, ask only about those choices before writing dependent tests. When the interface design is in question, consult `module-depth.md` in the project's `docs/principles/`, or in `~/src/github.com/Chrakimnas6/arche/docs/principles/` when it has none.

Test observable behavior through those seams, not internal implementation steps. Design new interfaces for testability within the agreed scope; do not invent additional behavior to test.

### 2. Red, Green, Repeat

Start with one test that proves the path works end to end. Then take the remaining behaviors one at a time, writing only enough code to pass the current test.

**Green is earned, not granted.** Never reach green by weakening the gate — deleting, skipping, or narrowing a test; loosening an assertion, tolerance, timeout, or retry count; adding a suppression (`//nolint`, `slither-disable`); `--no-verify`; branching product code on a test environment; or rewriting a plan's acceptance text to match what was built. If the gate itself is wrong, say so and leave that change for the user.

**Run the full suite once, when the change is finished.** While working, run the tests for what you changed. Before calling the change done, run the project's test command — the one `AGENTS.md` names, or the repo's default — even when the task named a single test file. In a plan phase, run the phase's Verification instead; the full suite runs at the plan's close-out. Every failure the full run shows goes in the report by name, including ones you did not cause.

### 3. Refactor

After all tests pass, look for refactor candidates:

- [ ] Extract duplication
- [ ] Deepen modules — see `docs/principles/module-depth.md`
- [ ] Consider what new code reveals about existing code
- [ ] Run the affected tests after each refactor step

**Never refactor while RED.** Get to GREEN first.

## Tests Worth Keeping

- **Name the break.** Before writing a test, name the bug that would make it fail. If you can't, don't write it.
- **No change detectors.** Don't pin a constant, exact wording, or private structure; test the behavior that depends on it. The exception is a declared contract with outside consumers — an ABI selector, event signature, storage layout, or wire format — where the exact bytes are the behavior.
- **Independent expected values.** Take the expected result from the spec or a worked example, never recomputed the way the code computes it.
