---
name: unit-test-discipline
description: >-
  You must use this skill when writing or changing production code that needs
  unit tests held to a strict standard. It enforces an execution-gated
  procedure: derive obligations before coding, write tests first, observe them
  fail, drive them green, and prove their detection strength rather than trusting
  a clean suite. It ships contract-based coverage rules, risk tiers and explicit
  N/A handling, plus rules against weak assertions and manipulated green gates.
---

# Unit Test Discipline

## Trigger
- Use when implementing a new unit, changing behavior, or fixing a bug: tests ship with the change, never as a follow-up task.
- Skip only for generated code, throwaway scripts, and pure configuration where behavior cannot regress.

## Procedure
- Take the test command from the project manifest, task runner, or CI workflow; never invent one.
- Scope the change: the directly edited unit and any caller whose behavior it changes.
- Before coding, state each scoped unit's contract: accepted input classes, promised outcomes, promised errors, and state changes.
- Write a failing test per obligation, then the minimum code passing it, then refactor while green; observe each test fail at least once against missing or wrong behavior.
- Answer the value test before each test: the bug class it detects and the distinguishing observable; no answer means no test.
- Treat failure as data: never delete, skip, quarantine, or weaken a test without naming the changed contract and getting an explicit decision.
- Keep one behavior per test, named `should_x_when_y`, structured Arrange-Act-Assert with no conditionals or loops.

## Coverage
- Derive obligations from the contract: one representative per behavioral input class, defined edges, each promised error identity, each promised state delta.
- Test both sides of every behavior with an inverse; a one-sided test cannot distinguish the behavior from a constant.
- Mark inapplicable categories `N/A — <contract clause or type making it impossible>`; "not important" is never a reason.
- Read `references/coverage-obligations.md` before deriving the list; it carries the partition rules, risk tiers, and detection-claim examples.

## Gate
- Read `references/coverage-obligations.md`; it carries the banned patterns and mock policy.
- Require handwritten literal expectations, never values computed from production code; reject change detectors, mirrors, tautologies, over-mocking, cross-testers, and logic in bodies.
- Require determinism: no network, no real clock, no unseeded randomness, no shared mutable state.
- Double only external boundaries, at most one mock per test; keep real collaborators and name each double's honesty mechanism.
- On critical paths, inject faults or mutants into changed lines only and justify every survivor before merging.
- Walk `assets/gate-checklist.md`; coverage categories are conditional, while evidence, assertion-strength, and determinism rules are mandatory.

## Assets
- `assets/gate-checklist.md` — the pass/fail checklist; embed it in CI to enforce the gate.
- `references/coverage-obligations.md` — the contract-based derivation rules and detection-claim examples.
