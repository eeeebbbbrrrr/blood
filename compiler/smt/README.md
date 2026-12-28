# Contract proofs with an outside solver

> Status: normative — invariants and rationale only; inspect live definitions with `blood map compiler/smt --sig --deps` and `blood show`.

See [Verification claims and evidence](verification.md) for the limits of the current BIR checks.

`blood proof [ROOT...]` checks entry conditions, postconditions and individual safety checks.
`compiler/smt` turns one BIR function into SMT-LIB 2 text (`encode.blood` and `script.blood`) and
validates replies (`protocol.blood`). `compiler/drive/profile/contracts.blood` finds the functions and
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

For a checked generic function, `scope[].specialization` identifies the exact linked
request and template. Its identity covers the closed type arguments, array extents,
selected implementations and their signatures, scalar constants referenced by the
body, target and checked ranges. Argument labels are for display. A successful
instance does not prove a statement for all substitutions. Selecting the generic
declaration directly keeps that obligation open, even after every linked case has
passed. Calls can use a checked scalar header only for the matching request.
An unresolved dictionary, open parameter or unsupported representation blocks strict
success. The compiler grants no algebraic law from a trait bound alone.

For a resolved scalar trait method, `specialization.method` gives the trait,
operation ordinal, selected implementation, provider, machine domain and law ID.
On signed or unsigned 8, 16, 32 and 64 bit integers the built-in proof rules for
`less` and `lt` require natural strict order. The rule for `eq` requires integer
equality. On unsigned inputs, `hash` must return the same value widened to u64.
These intentionally strong specifications can reject other lawful orderings and
hash functions. Each is a fresh obligation on every return for arbitrary arguments.
A caller uses it conditionally until the selected body proves the rule, all its
guards and termination. The supported fragment has read-only inputs, no failure
or service effects and no nested calls. Unresolved defaults and generated bodies
without a matching typed operation remain unsupported.

The proof inventory lists each local closure as a separate member. Its
`callback` identifies the enclosing request and lifted operation. Each
`callback_sites` entry connects an invocation to its construction and
captured slots. A stored `fn` value needs one definition and a complete
non-escaping chain of copies. A helper receiving a borrowed closure can
carry one captured scalar through a single known caller. Its `relay`
identifies that restricted context. Selecting the helper itself as a root
leaves its arbitrary callback parameter open.

The proof walk executes the selected closure on each invocation and carries
back mutable writes. The closure also owes its own guards and termination
for all scalar inputs. The proof-only call substitution leaves the linked
executable unchanged. Unknown targets, ambiguous assignments, nonlocal
exits, forwarded failures, escaping views and unsupported capture shapes
remain unresolved.

Use [exit policies](exits.md) with `--exits FILE` to require successful returns, restrict typed
failures and check postconditions or writes on specific errors.

## Reading the inventory

The driver walks every block of each selected, decoded BIR body before it chooses solver jobs.
Each scope member has a coverage classification and an expected count. An unavailable member
needs a reason. A trivial member has no checks at this level. A zero count on an excluded
member says nothing about its behavior.

Follow each member ID to its entry in `defs` when the count is positive. A check ID includes
the member and its BIR coordinates. Early returns join at the saved result used by the
postconditions. Each direct call with preconditions also has an obligation for safe evaluation
of those preconditions. A single trap refutes it.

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

### Following an arithmetic check or a trap

A member's `guards` list pairs the checked source with the expanded graph and
the linked BIR. Look for the same `goal` in the inventory. Each record carries
the original operand and projection step, its inline path and the instruction
or terminator where it landed. A source guard origin includes the member key,
kind, operand, projection step, inline owners and guard ordinal. Inserting
another guard can change later ordinals. Numeric coordinates belong to the
reported snapshot. The `source.guards` entries identify the independently
collected root sites at that snapshot.

Compare `before` and `after` to see what deterministic inference changed.
For example, `checked` to `proved` records an inference. A wrapping instruction
that acquired a no-wrap annotation records an optimization. A retained wrapping
operation has no overflow goal by default. A checked loop measure requires
its wrapping arithmetic to fit on every reachable iteration. An instruction generated by the compiler may
have no corresponding source site. Each required check stays in the inventory,
including generated traps and already annotated operations. Compiler-generated
assertion and bounds traps use a separate origin tied to the owner, unit,
guard inventory and precise BIR coordinate. Those records keep their source
block absent. They cannot substitute for a lost source guard.

To check for unintended wrapping, find the operation under `scope[].guards[]`
in the JSON listing. A guard with `can_check_wrap` true supports an extra
claim. Pass its `origin` to `blood proof --strict --no-wrap ORIGIN ROOT`.
Join multiple origins with commas. The option adds one safety goal for
each selected addition, subtraction, multiplication or negation. A stale,
duplicated or ambiguous origin fails the request. Re-list after an edit.

The operation still computes the modular result even if the extra claim
fails. The claim cannot erase a later counterexample. Other wrapping
operations in the same function, including deliberate masks, keep their
original semantics. Arithmetic in executable clauses uses checked mode
even in a wrapping function. Explicit wrapping primitives remain modular.

A missing, stale or ambiguous correspondence adds an unresolved entry even
if no checked instruction survives. Lifted closures and unsupported generated
forms lack independent declaration projections. The receipt is bound to the
solved unit. It records the compiler's decisions without independently proving
them. No solver result authenticates the lowering.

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
A caller must establish every precondition in order. The `requires-safety` result combines
call reachability and each guard encountered during evaluation, including nested helper
calls. The expected guard count and individual ordinals must match. A false
clause has a separate `requires` result at the caller. Only the passing edge supplies that
clause as an assumption. An unentered call is unreachable. Incomplete execution evidence
leaves safety unresolved.

Every successful return path must pass all postconditions in declaration order. The
encoder follows the lowered saved result and the state at each clause, including returns
that join after different assignments. Missing, repeated or bypassed checks prevent strict
acceptance.

For a function declaring `fails`, [lowering](../cfg/lower_bir/failures.blood) wraps a
successful result in tag zero. Only that tag can witness a successful exit or owe a
result refinement. Each error tag skips success clauses. Calls carry both the selected
payload and the final state into the caller's handler, default or propagation path.
An ordinary enum returned as a value counts as success for every variant.

The walk follows the emitted `defer` and `errdefer` copies in execution order.
A trap ends the path immediately. A mutable scalar keeps its writes on both success
and failure, and owes its refinement on both paths. The supported cases use distinct
unprojected mutable arguments, scalar results and flat error records with scalar
fields. Unsupported payloads, projected destruction, inconsistent cleanup masks
and cooperative interruption leave verification incomplete.

Strict success covers the recorded obligations under the stated scalar BIR premises. The driver
trusts the front end, typed scalar ownership bookkeeping, lowering and solver. External services,
native boundaries and non-scalar state can prevent strict acceptance even without clauses.
No mode removes a runtime check.

## Checking a guard

Each modeled guard asks whether the incoming path can reach a failing operation. Only the
continuation of a successful check may assume its predicate. This includes checked integer
operations for which the deterministic compiler already inferred safety. An explicitly
wrapping addition has no overflow precondition. Signed division and remainder check both
zero and the signed minimum paired with minus one. A body with only a safety check still
requires a separate witness of successful return.

For example, a postcondition that computes `r + 1` on a byte may hold on all returning
paths while the addition itself traps at 255. Read the separate `safety` verdict even when
`ensures` is proved. A refutation fails both exit policies. A missing guard answer stays
open. An `after_guard` ID identifies a preceding check that restricted the path. It need
not be the reason the later operation was unreachable.

An ordinary failed assertion follows its explicit trap edge. A built-in `TestCheck`
terminates the failing path according to [the test runtime](../../std/asserts.blood).
A call to a user-defined reporting function follows ordinary call semantics. A report
that returns can continue to a later check. Test harnesses can still be excluded from
the selected scope.

### Integer behavior

The scalar model covers signed and unsigned 8, 16, 32 and 64 bit integers.
Checked addition and subtraction compare an extended calculation with the
extended result of the original operation. Multiplication uses twice the
operand width. An invalid shift count is a guard failure in checked mode.
Masked shifts and rotations use the low count bits. A signed widening
preserves the sign, and narrowing keeps the low bits.

The encoder handles the low word and flag from unsigned carry and borrow
operations, including a local field projection. Registering the exact pair
shape as an intermediate does not admit arbitrary tuple inputs. The
[intrinsic tests](integer_intrinsics_tests.blood) also cover high products,
byte order, counting bits and conversions. The separate
[native](scalar_execution_tests.blood), [trap](scalar_traps_tests.blood)
and [interpreter](integer_guards_tests.blood) tests exercise boundary values.

Lengths are unsigned 64 bit quantities on both pointer widths. Their
capacity limit also applies to zero-sized elements. For other element
types the maximum addressable byte span on the selected target gives an
additional bound. If the layout is missing, the encoder cannot claim an
exact length witness.

The [witness decoder](witness.blood) binds each returned value to its
parameter position and projections at entry. It keeps the original
labels alongside integer widths and bit patterns. An inout argument
reports its value before any writes. Only the selected variant contributes
payloads. A sequence length supplies no element values. Complete scalar
coverage still requires source construction and replay checks before a
model can serve as an executable example.

Use `blood --json proof --solver PATH --minimize MANIFEST/ID TARGET`
with the selector from a prior refutation. Keep the same targets and
proof options. The driver regenerates the raw obligation, bypasses the
proof cache, asks for a fresh model and fixes all observed branch
decisions. It minimizes the magnitude of each parameter in order,
freezing each chosen value before proceeding. Equal magnitudes may
have either sign. The driver rechecks the full assignment against
the same violation, path and entry constraints.

`checked-scalars` means the solver confirmed the reduced values for a
matching primitive signature. `model-only` retains available observations
when public construction cannot be established. `unconfirmed` also covers
incomplete reduction or rechecking. At most 256 branch observations and
196 solver jobs are allowed. After 30 seconds the driver schedules no
further jobs. Individual solver timeouts still apply. This diagnostic
never executes source code, establishes a proof or replaces a finding.

### Incomplete executions

An opaque write invalidates affected values. If an unsupported operation
might change which exits are possible, later checks on affected paths and
the enclosing guarantee remain open. An earlier independent fault can
still refute the function. Shared terms refer only to immutable values.
Each check has its own key and can be queried independently. Exhausting
the formula or model projection budget leaves explicit unresolved entries.

### Reading a failure

JSON reports distinguish the source-level `diagnostic.key` from the
snapshot-specific `id`. The property names the expression under review.
Read the original definition, enclosing declaration and call location
when available. A fallback key identifies a diagnostic that lacks an
independent source correspondence. It cannot establish strict coverage.

A failed check can include a sequence of call frames, the exact operation
and its guard condition. The dependency chain indicates why a function
was included in the scope. It does not claim that a particular input
reached the function from the root. A block sequence is present only
when the path can be established without guessing at a join or cycle.
A missing answer, inconclusive evidence and an unreachable operation
have separate outcomes.

### Refined integers

A supported input refinement restricts the admitted values. The caller
must establish each parameter's refinement. The body must preserve the
refinements of returned values and the modeled mutable parameters.
A constructor check can fail independently of a refined return.
The predicate itself must match the imported range wherever evaluated.

The scalar fragment accepts exact conjunctions of integer intervals,
including nested aliases. The report presents signed bounds in signed
order. General predicates such as parity, unsupported generic
refinements and opaque mutable state stay open. The proof driver trusts
type-checker-only local conversions that do not survive as BIR operations.
This support does not lift the general restriction on mutable inputs.

## Reading the work report

See [reusing proof results](proof_cache.md) for cache modes, miss reasons and recovery.

JSON `metrics` applies to the current command. The driver records elapsed and solver
nanoseconds, the batch count, answer hits, worker limit, time and memory limits, and
per-tool attempts, follow-ups, retries, timeouts, faults and request and response bytes.
On a whole-report hit, `report_hit` is true. The previous tool identities remain visible
with zero new solver work. An answer hit alone also avoids starting the tool. Captured
reply bytes count accepted process output before protocol validation. The memory limit
reports the configured budget. Peak usage is unavailable.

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
| `z3` | `-memory:512 sat.random_seed=0 smt.random_seed=0` | 4.16.0, macOS arm64 |
| `cvc5` | `--incremental --produce-models` | Unverified |

The [driver](../drive/profile/solvers.blood) selects flags by executable basename.
Other names receive only the file path. After use the driver may query the version
of up to four recognized programs with a 250 ms limit each. The optional version
string is informational. Test the protocol on each backend release before relying on it.

Every selected solver receives each initial request, with one second per process
and a separate second for any necessary reachability follow-up. For a goal still
open after these replies, each solver receives a single-goal retry with up to
five seconds. Blood waits for all selected attempts before accepting a result.
At most eight workers run at once, further limited by the Blood job count.

A definite reply can resolve a timeout, an unknown or a failed attempt. If the
validated answers disagree about violation or reachability, Blood reports the
conflict and refuses the batch. No answer or report is saved for that attempt.
When several solvers supply consistent counterexamples, the earliest solver
in selection order supplies the displayed model. One backend can still be
wrong even if no other solver contradicts it.

Solvers run with a private working directory, null stdin, a small replacement
environment and separate 4 MiB limits for stdout and stderr. A truncated reply
cannot settle a goal. Blood limits scripts to 16 MiB and batches to 65,536 goals.
The initial requests, follow-ups and retries together can use 64 MiB of scripts,
64 MiB of reply text and 65,536 launches.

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

Check the entry and return witnesses for [`checked_year`](../../std/time.blood).
For [`hi4_leading_zeros`](../../std/text/fmt.blood), inspect both addition guards,
the postcondition and the return witness individually. Compare both modes using
the same compiler, target and solver.

### Query format

The strict floating-point profile uses SMT-LIB floating-point operations
with bit-vector inputs and outputs. The [operation table](ieee_ops.blood)
supplies the permitted formats, arities, conversion rules and definitions.
It requires binary32 or binary64, nontrapping arithmetic, nearest rounding
with ties to even, gradual underflow and explicit fusion only. A two-lane
fused multiply-add rounds once. The profile covers macOS arm64 and Linux
x86-64. NaN comparisons follow ordered equality and negated equality.
Payload bits cannot be inspected. Truncating remainder, half precision
and unsupported targets leave an open obligation.

For integer machine contracts the [encoder](encode.blood) emits a subset of SMT-LIB 2 `QF_BV` with Boolean and
fixed-width bit-vector terms. Inputs use `Bool` or 8, 16, 32 or 64 bits. Intermediate
terms can reach 128 bits for overflow checks. Signedness comes from operators such
as `bvslt` and `bvult`. The [validator](validate.blood) checks the entire encoding
before slicing, per-function answer lookup or solver execution. It accepts declarations,
parameterless definitions and Boolean assertions. Each symbol must be defined before
use. Decimal bit-vector constants must fit their width even when a solver would truncate
them. Arrays, quantifiers and floating-point terms fall outside this fragment.

For a [proof-only scalar header](mixed.blood), the executable body still uses
bit vectors. Its logical predicates may use mathematical integers. For example,
the result of this function can be compared to a number outside any machine type.

```blood
pub fn identity(x: u8) -> u8
    @proof {
        ensures { r => math.int(r) + 18446744073709551616 > math.int(x) };
    }
{
    x
}
```

Use `math.int(x)` to lift a signed or unsigned machine value with its sign
preserved. A conversion to `math.nat` and subtraction on naturals require
a nonnegative result. Division truncates toward zero. The remainder has the
sign of the dividend when nonzero. Both operations require a nonzero divisor.
Machine expressions inside a proof retain their range obligations, including
the signed minimum divided by minus one. Lift the operands before operating
on mathematical values. Use `math.narrow<u8>(n)` to require that the
mathematical result fits in a byte. Short-circuited operands and untaken
branches owe definedness only when reached.

A [direct caller](scalar_calls.blood) must establish a proof-only precondition
on the evaluated arguments. A function checks logical predicates within
their declared domain. An annotation cannot authorize the compiler to remove
or ignore an executable guard. Ordinary builds run without a solver.

The [finite expander](scalar_quantifiers.blood) enumerates booleans and byte
values and recognizes constant-guarded natural prefixes and singletons.
For example, `forall (i: math.nat) { i >= 4 || i < 5 }` needs only the
first four substitutions. The guard makes the predicate true everywhere
else. Every relevant substitution must be defined even if a witness already
satisfies an existential. Multiplicative expansion cost above 16,384 units
and unsupported domains leave the claim open. No sampled result can prove
a universal claim. A closed scalar header can contain entry and return
predicates. Additional proof constructs outside this fragment remain visible
as unresolved work.

Mixed queries use `set-logic ALL` and a restricted integer expression grammar.
The validator permits integer definitions but no free integer inputs.
Machine inputs retain their original widths and signed conversion operations.
Only quantifier-free terms reach the solver. The question stamp and replay
record distinguish this theory from a machine-only job.

The [script generator](script.blood) sets `:produce-models` to `true` and uses
`push`, `pop`, `check-sat`, `get-value` and `echo`. Backends must preserve the order
of the `@bad`, `@all` or `@reach` markers and echo the final `@end` marker
with its request digest. This digest covers the exact script prefix, including
a stamp for the goal identities and the full unsliced question. The [response
parser](protocol.blood) validates the whole transcript. For an unsatisfiable
query Z3 4.16.0 can exit 1 when the next command requests a model. Blood accepts
that specific missing-model response only in the matching request context.

## Replaying one private question

For a concrete regression input, see [Reproducing a counterexample in the interpreter](witness_replay.md).

Run `blood --json proof --list ROOT`. Copy the top-level `manifest` and the
chosen goal's `id`. Keep the root set, target, instance and additional
overflow selectors the same. For example, set the two shell variables
from the inventory and name an explicitly trusted solver.

```sh
blood --json proof --solver "$Z3" --replay "$MANIFEST/$ID" ROOT
```

This command bypasses both proof caches and rejects a changed inventory or
an unsupported question. It executes the selected obligation in isolation
with and without the term rewriter. A third query checks the equivalence
of the recorded replacements when necessary. Replaying a single goal
does not certify its enclosing scope. Use a separate strict run for that.
A mismatch, unknown result or refutation cannot give a successful result.

Only the replay command emits script text. The JSON includes versioned
replay metadata, compiler and solver digests, solver version observations,
flags, deadlines and size budgets. Each `queries[].script` is an SMT-LIB
file. Save it privately and pass it to the same trusted solver with the
recorded flags. The final echoed marker must equal the query's `request`.
An untrusted report is data and cannot select an executable for the driver.

To investigate a slow goal, add `--timeout-ms 10000` to the replay command.
The deadline applies per solver and query and accepts 1 to 30,000 milliseconds.
Replay defaults to 5,000. The same option with `--strict` sets both the
batch and individual retry deadlines, normally 1,000 and 5,000 ms.
Each attempt has its own limit. Neither the expansion budget nor the
question changes. Strict runs bypass both caches. Use the same limit for
`--review strict` and a strict comparison. The JSON metrics show each
deadline and the receipt binds the selected resources. A different
deadline changes the reviewed policy. Compare `request` values before
comparing results. A timeout leaves that attempt inconclusive.

The replay `comparison` distinguishes `agreement`, `matching-counterexample`,
`base-counterexample`, `variable-coverage`, `inconclusive` and
`inconclusive-timeout`. A conflict between conclusive variants or a failed
equivalence check returns `suspended`. Resolve the conflict before relying on
the claim. Backends that directly contradict one another stop the command
with a tool error.

`folded_owner` and `unfolded_owner` count the compiler's work for the whole
selected function before slicing. Each binder assignment contributes one
instance. The innermost binder of a group also counts a predicate instance.
Calls after the first expansion of a specification count as repeated calls,
including calls with different arguments. No solver instantiation is implied.

Each query includes the exact request size, operation counts, guidance and
timing. A symbolic product has two operands that both depend on declared
symbols through the surviving definitions. This syntactic test can count
products that simplify to constants. Timing sums wall time from launch
through collection across the selected backends. It excludes encoding,
script file writes and version checks. The counters never certify a result.

The calculation uses numbered symbols and omits source snippets and named
model values. Scripts can reveal constants and algorithm structure. The
compiler and tool IDs are evidence of what ran, not portable certificates.
An executable can still depend on dynamic libraries and its host environment.

## How folding is checked

Each changed term generates an equality against its original expression.
The encoder combines the possible disagreements in a balanced tree without
calling the rewriter on the equality or tree. An additional solver request
retains the declarations and definitions but omits entry assumptions.
This keeps even an impossible entry condition from hiding a faulty rule.
A counterexample to equivalence rejects the run. A missing answer keeps
that body's obligations unresolved. Affected responses are checked before
they can be saved. The report records the number of replacements and batches.

## What enters the encoder

After selecting the proof scope the driver reads the linked units and the matching
type, effect and ownership products from one live query session. It checks the
binding, concrete call targets, layouts and signatures against that snapshot.
A deferred loan, changed layout or invalid body is an input failure. This check
also runs for a report cache hit. The report key includes the final evidence and
the newly computed inventory.

The [replay](../link/proof/replay.blood) invokes the existing deterministic
checks on those bodies, before release-specific specialization. Only the checked
BIR goes to the proof driver. The return value cannot authorize native emission.
The [operation rules](../link/proof/rules.blood) distinguish modeled behavior,
operations needing a particular inventory entry or binding, and unsupported
behavior. The [intrinsic rules](../link/proof/intrinsics.blood) check the
registered calling conventions of the supported operations. These checks still
trust the compiler and its query store.

## Invariants and trust boundaries

- **Runtime checks stay enabled.** Builds ignore solver verdicts. `requires` and `ensures`
  stay runtime contracts. `compiler/prove` keeps its no-SMT rule and never depends on this package.
- **Strict runs bypass the answer and report caches.** For advisory runs
  [the cache](../drive/profile/proof/cache.blood) binds each answer to the ordered question
  and its position, compiler, target, model, theory, resource limits, solver executable bytes
  and flags. An unreadable tool disables reuse. An adapter must keep its behavior stable for
  the same executable and arguments, including any libraries or programs it invokes.
  Timeouts and unknown replies remain uncached. The [obligation keys](../drive/profile/proof/keys.blood)
  cover the checked body, specialization, contracts, typed exit policy, ownership, linked
  guards and relevant dependencies. Reports additionally bind source positions, the library,
  settings, selected exports and instance. A line move can reuse an answer while refreshing its
  diagnostic. `BLOOD_NO_VERDICT_CACHE=1` asks everything again.
- **Unknown values and effects have different consequences.** A lost scalar (`Val.Lost`) can
  take any value. A counterexample that depends on it is `unknown`. An opaque operation can
  invalidate every local. Unknown effects, traps or control flow leave affected checks and
  the enclosing postconditions unresolved. An earlier independent check can still fail.
- **A universal claim needs a clean `unsat` for its violation.** Match each solver reply to the exact ordered questions and
  closing marker of its script before joining a follow-up. Check the process outcome and validate
  every requested model value against its symbol and width. The expected missing-model error after
  `unsat` is allowed only when we requested a model. A timeout, unexpected error or malformed reply
  leaves work open for retry. A timeout or solver `unknown` stays unresolved and uncached. A
  broken protocol or failed tool without recovery is a command error.
  Even when the violation folds to `false`, the proof driver requests an explicit answer and checks reachability independently. A pure feasibility probe needs only the reachability answer.
- **A proof must be reached.** A check no input reaches is `unreachable`, because a contradictory
  `requires` would otherwise prove anything. For up to eight goals with distinct path conditions, the
  driver asks about each eligible goal independently in a single request. Other batches ask for
  one input reaching every eligible check. If the solver finds no such input, the driver follows
  up on unresolved checks individually. Shared conditions need only one assertion, and even
  an empty conjunction still requires a feasibility answer under the declaration's assumptions.
- **Rewrites keep every value.** `fold.blood` may only replace a term with one that is equal for every
  input, and `fold_tests.blood` tries each rule on every value of a small width. Checked expressions
  can share a definition. Each guard keeps its original index when queried separately. Slicing
  drops unused definitions and retains every `assert`. If the projected request exceeds the
  encoder budget, its goals remain unresolved. The driver enforces additional batch limits.
- **Inventory before encoding.** Walk the selected link before looking for contract clauses. A body
  without a clause stays in the inventory. An unavailable body needs an explicit reason.

## Proof blocks and scalar specifications

A [scalar specification](specs.blood) can be expanded inside a logical clause
when all referenced definitions are available and supported. This path accepts
public, monomorphic, acyclic definitions in the same module. Each call checks
all actual arguments, including unused ones, and every precondition before
using the body. Its expansion shares the quantifier budget. Additional
guarantees, unresolved definitions and unrelated declarations stay open.

An [entry proof block](ghosts.blood) sees the admitted input values before
the first executable statement in the outer block. Each `set` adds a version
of a ghost value. A snapshot keeps the preceding versions available to
`old[label](value)`. Each update must be defined and each assertion must be
defined and true. No assertion restricts later executable paths. Blocks that
need another observation point stay open until that point can be matched.

A local [`apply`](lemma_apply.blood) checks the actuals and each precondition
in a fresh instance of the lemma header. The [finite checker](../check/contracts/logic/lemmas.blood)
must establish the declaration and its dependencies for this exact source
inventory. Only later proof steps can use its conclusions, guarded by those
premises. A missing proof leaves the application open. The inventory records
the target owner, and the proof report links it to the declaration evidence.

## Checking a loop

```blood
pub fn count(n: u8) -> u8
    @proof { ensures { r => r == 0u8 }; }
{
    let i = n
    while i > 0u8 @proof { invariant i <= n; decreases(math.nat(i)); } {
        i = i - 1u8
    }
    i
}
```

The [induction pass](induction.blood) checks initialization before testing
the guard. It forgets values the loop can write, assumes the invariant at
an arbitrary iteration and checks the body with the guard true. It checks
preservation separately on every continuing edge after cleanup. The false
guard, any `break` and direct returns supply distinct exit states.

For the example above, an unsigned byte greater than zero can be decremented
safely. Its new value stays below the input bound and the natural number
strictly decreases. The only value that can leave through the false guard
is zero. Input zero also gives a concrete successful execution.

Look for `entry` and `back/N` in the logical goal IDs. A measure adds
`head` to check its domain at an arbitrary iteration. A tuple decreases
when its first changed component decreases. Each component must be a
defined natural number. A countermodel depending on an arbitrary iteration
can be unreachable from entry and remains inconclusive. A missing measure
leaves termination outside the claim.

The live path requires a checked correspondence for all cuts in a closed
scalar body. Unsupported arithmetic, untracked writes, unresolved calls
and uncovered cycles prevent strict success. The separate exit probe tries
paths with no back edge. If none succeeds it cannot establish absence of
successful executions after a continuation.

## Reading a progress report

The `discharge` rows distinguish a partial contract from termination.
A successful return on one path witnesses feasibility. Look at `progress`
and `progress_blockers` for the stronger result. For example, a local
decrement can be correct while the call preceding it can wait indefinitely.
An unverified dependency leaves the return guarantee conditional. A failed
descent check reports potential divergence and identifies the offending
edge. A request for guaranteed success or only error returns needs a closed
progress argument.

A [recursive component](recursion.blood) can use induction when every
member has a compatible natural measure, a checked scalar contract and
direct read-only calls. Each edge owes the callee's preconditions and a
strict lexicographic decrease. A failed member prevents the entire group
from closing. A concrete base case must still witness a successful return.
Wrapping and truncating steps, indirect calls, open specializations and a
loop inside the recursive body remain outside this fragment.

If a failing postcondition could depend on a hypothetical recursive
return, the verifier also asks whether it fails before any recursive
edge. A satisfying input on this exact path refutes the postcondition.
Absence of such an input leaves the full induction question unchanged.
Replay lists these separate checks as `folded-base` and `unfolded-base`
when available. The ordinary queries retain their own verdicts.

## Values and views

A [finite input](finite_sequences.blood) materializes at most 64 primitive
elements of a fixed array for logical sequence observations, direct indexed
reads of a read-only parameter, or portable byte vector loads. The logical
view includes length and ordered elements. A half-open slice permits both
endpoints at its length. Indexing there fails. For example, an update to
one position can be checked against an immutable functional update.

```blood
pub fn edited(xs: [u8; 4], b: u8) -> [u8; 4] @proof {
    ensures { r => seq_u8.equals(r, seq_u8.store(old(xs), 1, b)) };
} {
    let a = xs
    a[1] = b
    a
}
```

The [edit history](coherence.blood) distinguishes snapshots from live
overlapping views and records the path condition on each write. Exhausting
the edit budget of 256 or losing an alias leaves affected observations
unresolved. [Slice checks](windows.blood) account for parent offsets,
element size and target byte limits.

### Owned primitive buffers

The [buffer rules](buffers.blood) cover buffers of integer or Boolean
elements created in the current execution. A single-field wrapper such
as a vector or box can use these rules when lowered to the supported
operations. Arbitrary buffer parameters, hidden owners, owning elements
and calls lacking a checked body or adequate contract stay unresolved.

Each [lease](allocations.blood) names a storage history, an allocation
generation and a right to observe an initialized prefix. A move, release,
resize or relocation retires earlier rights. This conservative policy can
reject a view on an unrelated control-flow arm. Byte growth exposes space
to the runtime. The verifier accepts it only when an immediate trim
restores the initialized prefix before anything else can observe it.

A [bulk copy](buffers/copy.blood) checks the destination against guaranteed
capacity, requires the source to be live and writes no uninitialized gap.
An allocator may provide more space. Failure of a capacity obligation
means the request exceeds the guarantee, even if a particular allocation
could hold it. Copy counts must be literal and at most 64. All source
elements are read from one snapshot before any destination update.
Overlapping moves use the same owner. Transfers from another slice
require a separate backing. Higher-level vector moves must also check
the live destination length.

This model assumes successful allocation, preservation of the initialized
prefix, correct primitive destruction and overlap-safe transfer. It proves
neither allocator success nor code generation. The implementation
references are the Git blobs for the [runtime](../../std/rt/buf.blood)
`69c9497b68cf4b4460cd7c1174d8374aa10e26b9`, [native resize](../llvm/buf/resize.blood)
`8b1d512b3f3e3e4f7b2c3d839b5389ebb3bc77e8`, and [interpreter](../eval/interp_seq_bytes.blood)
`085bbb011ee8122689d7746e66285eed320ee078`.

## What a verdict covers

- `ensures` is proved for the function's own body, assuming its `requires` and its parameters' refined
  types. `requires` is proved at each direct call in the function's body. A supported direct
  call uses the [published contract](modular_calls.md). The strict result also needs current
  proof of every reachable implementation. A separate execution witness can establish that
  the function returns on some input.
- Integer terms use machine widths. A path that traps ends there. Arithmetic and bounds guards
  have their own inventory entries, including guards the earlier BIR pass marked proved.
  A proved postcondition still permits an arithmetic trap before the function returns.
- An initialized product can be read through a checked projection. An enum
  payload requires a dominating discriminant check. Uninitialized fields and
  unknown layouts leave the affected obligations open.
- A [read-only slice](windows.blood) must fit its parent and the target byte
  limit before offsets can be composed. Small array literals and repeated
  values support exact element selection within a fixed expansion budget.
  A possible write through an uncertain alias discards the old element facts.
- Unsupported cases include loops and recursion outside the induction fragment,
  floating point outside the profile above, unresolved function values and generic templates without
  a concrete instance.
- **Struct inputs are any field values.** A counterexample may name a value that no public function can
  build. State the invariant in `requires`, or read the verdict as "this function alone does not
  ensure it".
- A closure has its own ID under the function that holds it. What it is called with is not tracked, so its
  clauses are `proved` or `unknown`.
- A call through a function value has an unsupported entry. Its target clauses can be unknown.
  Resource limits and external effect behavior remain outside the advisory claim.
