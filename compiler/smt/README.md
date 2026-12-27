# Contract proofs with an outside solver

> Status: normative — invariants and rationale only; inspect live definitions with `blood map compiler/smt --sig --deps` and `blood show`.

See [Verification claims and evidence](verification.md) for the limits of the current BIR checks.

`blood proof [ROOT...]` asks an SMT solver whether a `requires` or `ensures` clause can fail for
any input. `compiler/smt` turns one BIR function into SMT-LIB 2 text (`encode.blood`) and reads the
answer (`script.blood`). It is pure: `compiler/drive/profile/contracts.blood` finds the functions and
`solvers.blood` runs the solvers.

## Choosing the scope

Use `blood --json proof --list [ROOT...]` for a solver-free inventory. Roots default to `.`.
Select a file, directory, package or exact symbol. Qualify a symbol as `pkg:ns.symbol` when
several declarations match, including private ones. Overlapping roots select each member once.
Use `--target TRIPLE` to override `BLOOD_NATIVE_TARGET` or the host target. The report identifies
the target and source snapshot. Run separate commands for packages with different FFI grants
or native callbacks. A shared proof link requires the same permissions at every root.

The `scope` array lists roots and linked dependencies, even functions with no contract. Follow
`dependencies` by `id`, inspect `premises` for external inputs and `reason` for exclusions. Tests need
a harness and generic declarations need concrete instantiations. To select a linked specialization
or closure, copy its `id` into `blood proof --instance ID [ROOT...]` with the same roots and target.
This selects that instance and its dependencies, including native callbacks required by the link.
An absent ID fails the command.

## Reading the inventory

The driver walks every block of each selected, decoded BIR body before it chooses solver jobs.
Each scope member has a coverage classification and an expected count. An unavailable member
needs a reason. A trivial member has no checks at this level. A zero count on an excluded
member says nothing about its behavior.

Follow each member ID to its entry in `defs` when the count is positive. A check ID includes
the member and its BIR coordinates. Two returns can have separate checks even when they quote
one source clause. Each direct call with preconditions also has an obligation for safe evaluation
of those preconditions. A single trap refutes it. The advisory encoder can miss guards, so the
absence of such a counterexample leaves safety open.

The `manifest` fingerprint covers the inventory and premises before solving. Both commands
use that inventory. Listing stops before encoding. A solve gives an explicit unknown for any
check that cannot be answered. New, repeated or mismatched clause results fail reconciliation.
The fingerprint detects accidental omissions, including the loss of a member with no checks.
Its IDs are local to this snapshot and target. It cannot guarantee that earlier lowering
preserved source obligations or authenticate a stored verdict.

## Choosing an exit policy

Use `blood proof --strict [ROOT...]` for a fresh check of the entire linked scope. Listing
and strict mode are mutually exclusive. The default advisory run still shows unresolved work.
The JSON fields `strict`, `listed` and `ok` correspond to the selected mode and the process status.

| Result | Advisory exit | Strict exit |
|---|---:|---:|
| Complete evidence, including a justified dead branch or a trivial scalar body | 0 | 0 |
| Refuted contract | 1 | 1 |
| Missing work, additional trust, abstraction, unresolved guard or timeout | 0 | 1 |
| Empty input domain or no possible successful return | 0 | 1 |
| Invalid configuration, damaged report or unrecovered solver error | 2 | 2 |

An input witness must pass all ordered entry clauses. A separate exit witness must reach a
successful return. A witness establishes possibility only. An uninhabited domain and a missing
normal exit have separate counts and verdicts. Strict mode accepts neither as an exception.
Calling an unreachable branch dead requires evidence that the enclosing function can return.
A call that is never entered also cannot trap while evaluating its preconditions. For reached
calls, precondition evaluation safety can still be unresolved.

Strict success covers the recorded obligations under the stated scalar BIR premises. The driver
trusts the front end, typed scalar ownership bookkeeping, lowering and solver. External services,
native boundaries and non-scalar state can prevent strict acceptance even without clauses.
Arithmetic guards have no independent solver discharge yet. No mode removes a runtime check.

## Invariants and trust boundaries

- **Advice, not a guard.** No check is removed and no build reads a verdict.
  `requires` and `ensures` stay runtime contracts. `compiler/prove` keeps its no-SMT rule and never
  depends on this package.
- **Solvers race.** The first one installed gets each function's questions with a short limit, and the
  second gets what that leaves open. The rest goes to all of them at once: the first definite answer
  wins and the others are killed. So one wrong solver is enough for a wrong verdict. `--solver A,B`
  picks them.
- **Strict runs bypass the answer and report caches.** For advisory runs `proof_cache.blood` keeps a function's verdicts in the store, under
  everything its solvers are told, the solvers themselves and the compiler. A question that ran out of
  time is not kept. A finished report is keyed by the sources, library, settings, target, selected
  exports and instance, so an unchanged run can skip encoding. `BLOOD_NO_VERDICT_CACHE=1` asks
  everything again.
- **A solver is a trusted outside program.** Blood ships none and `check`, `test` and `build` never
  start one. `--list` shows the clauses without a solver.
- **Unknown code only adds behaviours.** Whatever the encoder does not follow (`Val.Lost`) can take any
  value. So `proved` still holds, and an input that depends on such a value is reported as `unknown`
  with the reason, never as `refuted`. An op the encoder has no rule for may write every local.
- **A universal claim needs a clean `unsat` for its violation.** Match each solver reply to the exact ordered questions and
  closing marker of its script before joining a follow-up. Check the process outcome and validate
  every requested model value against its symbol and width. The expected missing-model error after
  `unsat` is allowed only when we requested a model. A timeout, unexpected error or malformed reply
  leaves work open for retry. A timeout or solver `unknown` stays unresolved and uncached. A
  broken protocol or failed tool without recovery is a command error.
  A violation that folds to `false` still needs a reachability answer.
- **A proof must be reached.** A check no input reaches is `unreachable`, because a contradictory
  `requires` would otherwise prove anything. One question asks for an input that reaches all of a
  function's checks, which settles each of them. When there is none, each is asked about alone.
- **Rewrites keep every value.** `fold.blood` may only replace a term with one that is equal for every
  input, and `fold_tests.blood` tries each rule on every value of a small width. Slicing a script
  drops definitions no question uses, and never an `assert`.
- **Inventory before encoding.** Walk the selected link before looking for contract clauses. A body
  without a clause stays in the inventory. An unavailable body needs an explicit reason.

## What a verdict covers

- `ensures` is proved for the function's own body, assuming its `requires` and its parameters' refined
  types. `requires` is proved at each direct call in the function's body. Calls are followed into their
  bodies up to a limit, so a callee's `ensures` is not needed and not assumed.
- Integer terms use machine widths. A path that traps ends there. Arithmetic and bounds guards
  have their own inventory entries, including guards the earlier BIR pass marked proved.
  A proved postcondition still permits an arithmetic trap before the function returns.
- **Not followed yet:** loops (a local a loop writes becomes unknown), recursion, floating point, the
  elements of arrays and slices (lengths are exact), calls through function values, and generic
  templates without a concrete instance.
- **Struct inputs are any field values.** A counterexample may name a value that no public function can
  build. State the invariant in `requires`, or read the verdict as "this function alone does not
  ensure it".
- A closure has its own ID under the function that holds it. What it is called with is not tracked, so its
  clauses are `proved` or `unknown`.
- A call through a function value has an unsupported entry. Its target clauses can be unknown.
  Resource limits, effect behavior and termination remain outside the advisory claim.
