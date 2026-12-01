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
- Write a failing test for each contract-derived obligation, then the minimum code that makes it pass, then refactor while the suite stays green.
- Name the defect each test would catch before writing it; a test whose claim is only "it returns" or "it does not crash" is not protection.
- Observe each test fail at least once against missing or deliberately wrong behavior; a test never seen failing may be a false positive.
- Treat failure as data: never delete, skip, quarantine, or weaken a test to clear the gate without naming the changed contract and getting an explicit decision.
- Keep one behavior per test, name it `should_x_when_y`, and structure it Arrange-Act-Assert with no conditionals or loops in the body.
- Loop generate, run, inspect, repair until the gate passes; never report done on a suite whose failure you have not observed.

## Coverage
- Derive obligations from the changed unit's contract: one representative per behavioral input class, edges the contract defines, each promised error identity, and each promised state delta.
- Mark an inapplicable category `N/A — <contract clause or type that makes it impossible>`; "not important" is never a reason.
- Read `references/coverage-obligations.md` before deriving the list; it carries the partition rules, risk tiers, and detection-claim examples.

## Gate
- Reject assertions that are tautological, only check non-null, or sit inside a try/catch that swallows the failure.
- Require determinism: no network, no real clock, no unseeded randomness, no shared mutable state between tests.
- Mock only external boundaries and keep real dependencies where feasible; an over-mocked test hides how much protection it actually gives.
- On critical paths, inject faults or mutants into the changed lines only and justify every survivor before merging.
- Walk `assets/gate-checklist.md`; coverage categories are conditional, while evidence, assertion-strength, and determinism rules are mandatory.

## Assets
- `assets/gate-checklist.md` — the pass/fail checklist for every change; embed it in CI when the project wants an enforced gate.
- `references/coverage-obligations.md` — the contract-based derivation rules and detection-claim examples.