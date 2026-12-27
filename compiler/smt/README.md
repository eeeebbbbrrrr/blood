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

### Following a clause across edits

The optional `source` record on a member describes the checked declaration. Its
`owner` can differ from the dispatch member. A generated function also needs an
`expansion` tying the producing declaration to its output slot. The record includes
ordered preconditions and postconditions, parameter and result binders, return and
failure paths, cleanup copies, call sites and the overflow mode. The `ownership`
digest binds the concrete ownership annotations to the report.

For a contract, its evaluation or a feasibility check, compare the goal's `origin`
across edits within the same workspace lineage. It includes the target, source
member, concrete instance, signature and kind of check. At a call, it also includes
the concrete callee and its source key. The zero-based `ordinal` identifies a clause,
`call` is the source call ordinal and `occurrence` separates copies such as repeated
cleanup. Inserting a new clause or call can renumber later ones. A changed owner,
signature, target or expansion can replace these keys. Paths and display locations
are recomputed separately. A stable origin by itself never permits proof reuse.

The checked graph and BIR coordinates refer to the reported snapshot. Guard and
unsupported entries still use BIR coordinates. A missing or ambiguous source
projection blocks strict acceptance. Lifted closures and unsupported generated
forms have no independent declaration projection. Ownership annotations still
depend on the compiler. No solver result authenticates the lowering.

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

## Choosing a solver

Blood ships no solver. On macOS and Linux, `blood proof` searches absolute host
`PATH` entries in the order below. Discovery skips paths through the project, relative
directories, files with multiple links, and untrusted owners or writable components.
A sticky shared ancestor may contain a private directory. Blood checks permissions
and file identity during discovery. It does not lock a binary against replacement.

Pass `--solver A,B` to select only those programs. Every selection must resolve.
A path containing a directory separator explicitly trusts the named program,
including a file inside the project. Use an absolute path to a trusted installation.
Windows requires such an explicit native executable selection. A solver gets the
privileges of the user running Blood. Process limits do not sandbox malicious code.
`--list`, ordinary checks, tests and builds need no solver.

| Executable name | Flags before the temporary `.smt2` file | Tested version for this protocol |
|---|---|---|
| `yices-smt2` | `--incremental` | Unverified |
| `bitwuzla` | `--produce-models` | Unverified |
| `z3` | `-memory:512` | 4.16.0, macOS arm64 |
| `cvc5` | `--incremental --produce-models` | Unverified |

The [driver](../drive/profile/solvers.blood) selects flags by executable basename.
Other names receive only the file path. Blood skips version negotiation. Test the
protocol on each optional backend release before relying on it.

The first solver gets a one-second deadline per function and another second for a
reachability follow-up if needed. The second gets four seconds per remaining batch.
Each remaining goal gets a race with up to five seconds per attempt. The first
definite answer wins, so a single incorrect backend can change a verdict. At most
eight workers run at once, further limited by the requested Blood job count. A free
slot admits the next solver. A completed race cancels its outstanding processes.

Solvers run with a private working directory, null stdin, a small replacement
environment, and separate 4 MiB limits for stdout and stderr. A truncated reply
cannot settle a goal. Blood checks the estimated size before building queries,
allowing 16 MiB per script, 64 MiB per batch and 65,536 goals. Each pass can
retain up to 64 MiB of reply text. The final retries share a 64 MiB script budget
and a maximum of 65,536 launch attempts. Deadlines still apply to every process.

The Z3 command sets its own memory limit. The driver also requests a 512 MiB
child budget. On macOS and Linux this uses resident memory samples of the solver
process. Brief spikes and memory used by other processes can escape sampling.
On Windows a job limits committed memory before the child starts running.
The proof driver watches for interrupt and termination signals while solving.
A cancellation stops new launches and reaps active children. An interrupted
batch does not publish a proof report or solver answers.

Keep experimental wrappers simple. They receive no inherited application secrets
or custom tool locations and must use absolute paths to any supporting programs.

### Reproducing the Z3 reference

Set `Z3` to the absolute path of the executable. The tested macOS arm64 binary reports
`Z3 version 4.16.0 - 64 bit` and has SHA-256
`edae32f9e37ea4b5bb35310d72f0e352d0dc07626cac4e9e30bc1ea9a5bc8efb`.
Check the digest before running it. Other builds of the same version can have different
digests. Blood trusts the executable at the supplied path and does not enforce the pin.

```sh
shasum -a 256 "$Z3"
"$Z3" --version
```

From the repository root, use a compiler that supports `blood proof` and select only
the pinned solver. Record the compiler version, Git revision, solver digest and JSON reports
to compare runs against the same target and snapshot.

```sh
blood --version
git rev-parse HEAD
export BLOOD_STD_STORE=0
blood load --stage-only .
blood --json proof --list std.hi4_leading_zeros std.checked_year
blood --json proof --strict --solver "$Z3" std.checked_year
BLOOD_NO_VERDICT_CACHE=1 blood --json proof --solver "$Z3" std.hi4_leading_zeros
blood --json proof --strict --solver "$Z3" std.hi4_leading_zeros
```

The reference run on `aarch64-apple-darwin` listed six obligations.
[`checked_year`](../../std/time.blood) passed strict mode with an inhabited domain
and a successful return. [`hi4_leading_zeros`](../../std/text/fmt.blood) had a proved
postcondition and three unknowns covering two addition guards and the return witness.
Its advisory run exited 0. The final command deliberately exercises strict exit 1.

### Query format

The [encoder](encode.blood) emits a subset of SMT-LIB 2 `QF_BV` with Boolean and
fixed-width bit-vector terms. Inputs use `Bool` or 8, 16, 32 or 64 bits. Intermediate
terms can reach 128 bits for overflow checks. Signedness comes from operators such
as `bvslt` and `bvult`. The [validator](validate.blood) checks the entire encoding
before slicing, per-function answer lookup or solver execution. It accepts declarations,
parameterless definitions and Boolean assertions. Each symbol must be defined before
use. Decimal bit-vector constants must fit their width even when a solver would truncate
them. Arrays, quantifiers and floating-point terms fall outside this fragment.

The [script generator](script.blood) sets `:produce-models` to `true` and uses
`push`, `pop`, `check-sat`, `get-value` and `echo`. Backends must preserve the order
of the `@bad`, `@all` or `@reach` markers and the final `@end`. For an unsatisfiable
query Z3 4.16.0 can exit 1 when the next command requests a model. Blood accepts
that specific missing-model response only in the matching request context.

## Invariants and trust boundaries

- **Runtime checks stay enabled.** Builds ignore solver verdicts. `requires` and `ensures`
  stay runtime contracts. `compiler/prove` keeps its no-SMT rule and never depends on this package.
- **Strict runs bypass the answer and report caches.** For advisory runs
  [the cache](../drive/profile/proof_cache.blood) keys answers by the question, compiler
  identity, solver paths, flags, file sizes and change times. A timed-out question stays
  open. A finished report also depends on the sources, library, settings, target, selected
  exports and instance, so an unchanged run can skip encoding. `BLOOD_NO_VERDICT_CACHE=1` asks
  everything again.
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
