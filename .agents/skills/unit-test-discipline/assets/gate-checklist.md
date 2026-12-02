# Unit Test Gate Checklist

Check every item before reporting the change complete. Coverage items may be N/A only with a contract-based reason; evidence, assertion-strength, and determinism items are mandatory.

## Value and detection
- [ ] The changed unit's accepted inputs, promised outcomes, errors, and state changes are stated.
- [ ] Each test names the concrete bug class it detects and the observable that distinguishes correct behavior; no answer meant no test.
- [ ] Each test failed at least once against missing or deliberately wrong behavior before it was trusted.
- [ ] No test exists only to execute a line, return a value, or prove that the unit does not crash.
- [ ] Every behavior with an inverse is tested on both sides; a one-sided test cannot distinguish the behavior from a constant.

## Runnability
- [ ] Tests compile and run with the project's own test command.
- [ ] No test fails, is skipped, or is quarantined to clear the gate; an existing exclusion needs a contract-level disposition and explicit approval, and provides no red-to-green evidence.
- [ ] The suite runs from a clean checkout with no manual setup steps.

## Assertion strength
- [ ] Every test asserts a handwritten literal expected value, exception identity, or exact state delta; nothing computed from production code.
- [ ] No assertion is tautological, only a non-null check, duplicated production logic, or missing because it sits in a try/catch.
- [ ] Object returns are checked field by field with literals, not just for existence.
- [ ] Assertions target observable behavior through the public interface, never call order, call counts, or private interactions.
- [ ] No banned pattern survives: change detector, implementation mirror, tautology, computed expectation, over-mocked isolation, cross-tester, or logic in the body.

## Coverage obligations
- [ ] One representative exists for each behavioral input class admitted by the contract.
- [ ] Every reachable branch is exercised, including error and default arms.
- [ ] Every contract-defined boundary is tested on both sides where behavior changes.
- [ ] Every promised error has a test asserting its exact identity.
- [ ] Every promised state change is verified before and after the action.
- [ ] Null, empty, negative, zero, minimum, and maximum cases are covered where the type or contract admits them, or marked `N/A — <contract clause or type that makes it impossible>`.
- [ ] Every inapplicable coverage category is marked `N/A — <contract clause or type that makes it impossible>`.

## Isolation and determinism
- [ ] No network calls, real clock reads, or unseeded randomness.
- [ ] Each test sets up its own data and shares no mutable state with another test.
- [ ] Real in-process collaborators stay real; only external boundaries are doubled, at most one mock per test.
- [ ] Every double names its honesty mechanism: the contract test, adapter check, or gateway that reveals drift.
- [ ] Tests clean up after themselves and leave no residue for the next run.

## Quality
- [ ] One behavior per test, named in the form `should_x_when_y`.
- [ ] Arrange-Act-Assert structure with no conditionals or loops in the body.
- [ ] Setup shared by several tests lives in a fixture or helper, not copy-pasted.
- [ ] A failure message points at the exact expectation that broke.

## Risk tier and fault detection
- [ ] Each changed unit is classified as standard or critical with a stated reason.
- [ ] Critical units inject faults or mutants into changed lines and record each result.
- [ ] Large-input critical units either define an invariant or property test or mark it N/A with a contract reason.
- [ ] Every surviving mutant is justified by equivalent expression, defensive code, or unreachable behavior; otherwise the test or obligation is incomplete.
