# Contract-Based Coverage Obligations

An obligation exists where the unit's contract admits a distinction and a plausible defect can exploit it.
Coverage categories are conditional; evidence rules in the skill are mandatory.

## Derive from the contract

- State the accepted inputs, promised outputs, promised errors, and state changes before selecting tests.
- Partition inputs by behavior, not by data type: one representative per behavioral class, plus each boundary where the contract changes behavior.
- Cover every reachable branch, including error and default arms; a branch no contract admits is dead code to inspect, not a test to invent.
- Assert each promised error's exact identity and each promised state delta, including cleanup where the contract requires it.
- Add null, empty, negative, zero, minimum, or maximum cases only when the type or contract admits them.
- Mark an inapplicable category `N/A — <contract clause or type that makes it impossible>`; "not important" is not a valid reason.

## Tier by risk

- Standard tier: every changed unit uses contract partitions, representative cases, promised errors, and state changes.
- Critical tier adds fault injection or mutation on changed lines and property or invariant tests where the input space is large.
- A unit is critical when failure can lose data, lose money, grant access, or breach a security boundary.
- Treat silent production corruption as critical only when the tier reason names the undetected state and its operational consequence.
- State the tier and reason before writing tests; do not lower the tier to avoid a failing obligation.

## Require a detection claim

- Before writing each test, name the concrete defect it kills and the observable that distinguishes correct behavior.
- Reject claims such as "it returns a value," "it does not crash," or "the line ran"; these prove execution, not correctness.
- Prefer exact expected values, exact error identity, or an exact state delta over broad parent types and non-null checks.
- Mutate only changed lines on critical paths; each surviving mutant is either a missing obligation or a test-strength defect to explain.
- A mutant that only changes equivalent expression, defensive code, or unreachable behavior may be accepted only with a recorded reason.

## Worked derivations

### Non-nullable integer within a fixed range

- Contract: reject values outside `1..100`; return the square for valid input; no state change.
- Obligations: `1`, `100`, one value inside the range, and values on each invalid side; assert the exact validation error.
- `N/A — null is rejected before the unit, confirmed by test or inspection; empty and negative-string inputs do not exist; state delta is none.`
- Detection claims: `<= 1` instead of `< 1` is caught at `1`; reversed comparison is caught by both outside values; wrong square is caught by an exact expected value.

### Non-nullable string parser with two grammar branches

- Contract: accept `"a"` or `"a b"`; reject every other shape with one specific parse error; no side effects.
- Obligations: one representative per grammar branch, the empty string, the boundary between valid branches, and one representative per invalid partition; assert the exact parse error.
- `N/A — null is outside the typed public contract; numeric boundaries and collection-size cases do not apply.`
- Detection claims: a branch that accepts every string is caught by invalid input; a parser that swaps the two meanings is caught by an exact structural result.

### State-changing repository method

- Contract: persist one entity, leave existing entities unchanged, and roll back completely if persistence fails.
- Obligations: the persisted delta, unchanged existing state, and the exact rollback state after an injected persistence failure.
- `N/A — no collection-size, numeric-range, or string-empty contract applies; null persistence is represented by the documented failure case.`
- Detection claims: an extra write, a missing write, and partial rollback each require a distinct observable assertion.
- Critical tier: mutate the write and rollback paths; equivalent transaction bookkeeping may be exempt only with a recorded reason.

## Gate interpretation

- Keep red-to-green observation, assertion-strength checks, determinism, and explicit anti-gaming rules mandatory.
- A coverage box may be checked only when its contract-derived tests exist, or marked N/A with the required reason.
- A clean suite never overrides an unmet obligation; report the missing proof instead of weakening the assertion.
