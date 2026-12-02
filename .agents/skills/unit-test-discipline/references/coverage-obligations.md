# Contract-Based Coverage Obligations

A test ships only if it reduces risk: it must fail when the behavior breaks and pass when only the implementation changes. Fidelity without resilience is a change detector; resilience without fidelity is decoration.

## The value test

- Before writing each test, answer: what concrete bug class does this detect, and what observable distinguishes correct behavior.
- No answer means no test; delete the plan instead of writing a test that hopes to prove useful.
- Reject claims such as "it returns a value," "it does not crash," or "the line ran"; these prove execution, not correctness.
- Regression tests always pass the value test: the bug escaped before, so the test names the exact defect that must never return.
- Cover the inverse of every behavior where the contract admits one: allowed and denied, match and non-match; a one-sided test cannot distinguish the behavior from a constant.
- Prefer exact expected values, exact error identity, or an exact state delta over broad parent types and non-null checks.

## Derive obligations from the contract

- State the accepted inputs, promised outputs, promised errors, and state changes before selecting tests.
- Partition inputs by behavior, not by data type: one representative per behavioral class, plus each boundary where the contract changes behavior.
- Cover every reachable branch, including error and default arms; a branch no contract admits is dead code to inspect, not a test to invent.
- Assert each promised error's exact identity and each promised state delta, including cleanup where the contract requires it.
- Add null, empty, negative, zero, minimum, or maximum cases only when the type or contract admits them.
- Mark an inapplicable category `N/A — <contract clause or type that makes it impossible>`; "not important" is not a valid reason.

## Banned patterns

- Change detector: duplicates production logic in the test, then asserts equality; it passes while code is unchanged and catches nothing but edits.
- Implementation mirror: asserts call order, call counts, or private-method interactions; any behavior-preserving refactor breaks it.
- Tautology: asserts a value the test itself constructed, such as expecting what a stub returned or checking non-null on a literal just built.
- Computed expectation: builds the expected value by calling production code or reimplementing its algorithm; test and code then share the same bug.
- Over-mocked isolation: every collaborator replaced so the test verifies wiring, not behavior; keep real in-process collaborators and double only external boundaries.
- Cross-tester: extra assertions about an already-covered behavior smuggled into a neighboring test; one behavior, one test, tested once.
- Logic in body: conditionals, loops, or dynamic inputs inside the test; each test is one straight-line Arrange-Act-Assert with literal fixed inputs.

## Mock policy

- Default to real collaborators: value objects, domain models, and in-memory fakes stay real; mock only what crosses an external boundary such as network, disk, clock, or randomness.
- No more than one mock per test; a test needing more reports an over-coupled unit, so narrow the unit before adding doubles.
- Never stub what you do not own: third-party SDKs, ORM clients, and HTTP clients hide behind a thin gateway the team owns, and tests double the gateway.
- Every double needs an honesty mechanism: a contract test, an adapter integration test, or a stated check that reveals when the double stops matching reality.
- Prefer state verification over interaction verification: assert returned values, persisted state, or emitted events, and verify a mock call only when the outbound interaction is itself the contracted behavior.

## Minimal inputs

- Feed each test the simplest input that proves its point: literal fixed values, no irrelevant fields set, no magic data copied from production fixtures.
- Expected values are literals written by hand, never computed; if the expectation needs the algorithm to produce it, the test is a change detector.
- Setup shared by several tests lives in a factory or helper with a name stating its intent, never copy-pasted and never in an abused shared hook.

## Tier by risk

- Standard tier: every changed unit uses contract partitions, representative cases, promised errors, and state changes.
- Critical tier adds fault injection or mutation on changed lines and property or invariant tests where the input space is large.
- A unit is critical when failure can lose data, lose money, grant access, or breach a security boundary.
- Treat silent production corruption as critical only when the tier reason names the undetected state and its operational consequence.
- State the tier and reason before writing tests; do not lower the tier to avoid a failing obligation.
- Mutate only changed lines on critical paths; each surviving mutant is either a missing obligation or a test-strength defect to explain.
- A mutant that only changes equivalent expression, defensive code, or unreachable behavior may be accepted only with a recorded reason.

## Worked examples

### Boundary derivation: integer in `1..100`

- Contract: reject values outside `1..100`; return the square for valid input; no state change.
- Obligations: `1`, `100`, one value inside the range, and values on each invalid side; assert the exact validation error.
- `N/A — null is rejected before the unit, confirmed by test or inspection; empty and negative-string inputs do not exist; state delta is none.`
- Value claims: `<= 1` instead of `< 1` is caught at `1`; reversed comparison is caught by both outside values; wrong square is caught by an exact literal expectation.

### State change with rollback (critical tier)

- Contract: persist one entity, leave existing entities unchanged, and roll back completely if persistence fails.
- Obligations: the persisted delta, unchanged existing state, and the exact rollback state after an injected persistence failure.
- `N/A — no collection-size, numeric-range, or string-empty contract applies; null persistence is represented by the documented failure case.`
- Critical tier: mutate the write and rollback paths; equivalent transaction bookkeeping may be exempt only with a recorded reason.

### Bad-to-good: service over a repository

- Bad: stub the repository to return `userA`, call the service, assert the result equals `userA`; this asserts the stub, not the service, and survives any breakage in mapping logic.
- Good: seed an in-memory repository with a stored row, call the service, assert each mapped field literally; swapping two fields or dropping one fails the test.
- Bad: assert `save` was called once with any argument; a refactor that inlines the call, or a bug that saves the wrong entity, both pass silently.
- Good: assert the persisted state before and after the call, plus the exact error identity when persistence fails; behavior is verified through state, not call observation.

## Gate interpretation

- Keep red-to-green observation, assertion-strength checks, determinism, and explicit anti-gaming rules mandatory.
- A coverage box may be checked only when its contract-derived tests exist, or marked N/A with the required reason.
- A clean suite never overrides an unmet obligation; report the missing proof instead of weakening the assertion.
