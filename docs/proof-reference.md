# Blood proof reference

Status: normative for the verification branch. The [grammar proposal](proof-grammar.md)
covers the intended syntax. Recognition, binding, finite checking and solver
translation are separate stages. Consult the completed report to see which
claims were checked for a particular function.

## Two kinds of condition

```blood
pub fn midpoint(lo: u32, hi: u32) -> u32
    requires lo < hi
    ensures { r => lo <= r && r < hi }
{
    lo + (hi - lo) / 2u32
}
```

Executable conditions retain their ordinary behavior. A caller must establish
the callee's requirements in order. Under those requirements the body owes
its safety checks and guarantees at successful returns. A modular proof
uses the selected contract, including its admitted effects, writes and failures.
Unresolved callee checks stay visible in the linked scope. A countermodel for
an abstract callee may be impossible with the actual implementation.

A header `@proof { requires P; ensures { r => Q }; }` supplies logical
conditions after the ordinary signature and executable contracts. Logical
syntax is erased before native code generation. Executable guards remain at
unverified boundaries. A later assumption cannot make a previous operation
safe. A return binder belongs to its clause. Returning an ordinary enum
is a successful exit even if a variant is named like an error.

## Expressions

* Predicates have type `bool`. Short-circuit operators guard their right
  operand. Each evaluated expression must be defined. Proving a partial
  predicate includes proving its domain.
* Machine values retain width and sign. Check shifts, overflow, division by
  zero, signed division overflow, casts and every indexed read. The executable
  body's overflow policy applies there. Use `--no-wrap` with eligible
  inventory origins to add a mathematical non-wrapping claim.
* `math.int(x)` lifts to a mathematical integer. `math.nat(x)` also requires
  nonnegativity. Natural subtraction must remain nonnegative.
  `math.narrow<u16>(x)` needs an in-range argument. Integer division truncates
  toward zero. The remainder has the sign of the dividend when nonzero.
  Use `math.len(xs)` for a logical length. Representation observations such
  as `math.size(x)` need a supported model. Numeric literals need a type
  from their context. Integer refinements constrain parameters,
  construction, mutation and return.
* `forall (i: math.nat) { i >= 4 || i < 5 }` checks a bounded prefix. The
  guard makes the predicate true outside the prefix. `exists (b: bool) { b }`
  has a witness. All relevant substitutions must be defined. The scalar
  solver path expands finite boolean and byte domains and supported constant
  bounds. Unsupported ranges and expansion over 16,384 work units leave an
  open goal. No sampled domain establishes a universal claim.
* Sequence observations use the checked collection model, its initialized
  length and a live view. See [search and merge](../examples/sequence/reference.md)
  for witnessed positions and [sorting](../examples/sequence/src/sort.blood)
  for a distinct input position per output, including equal keys.

## State and outcomes

| Form | Obligation |
| --- | --- |
| `old(x)` | Read the defined entry value at this place. |
| `modifies(x, xs[i]);` | Bound writes to the specified places. Establish bounds and storage identity. An empty frame admits no writes. |
| `succeeds P;` | Establish successful termination for each admitted input satisfying the entry predicate. |
| `fails { E as e when (P) => Q modifies(x) };` | On propagation of the checked type, prove the entry guard, payload predicate and permitted writes. |
| `fails {};` | Exclude every propagated typed failure. |
| `only_errors;` | Require termination in a listed error on every admitted input. This needs a nonempty list and excludes `succeeds`. The missing normal exit still fails strict mode. |

Omitting a failure list leaves the declared alternatives unrestricted by
that clause. A present list restricts exits to its rows. Handled failures
continue at the handler. Propagated failures must satisfy the relevant
post-cleanup conditions. The [exit policy file](../compiler/smt/exits.md)
can add claims. Check each claim against the unfiltered paths. A trap is
neither a typed failure nor a successful return.

## Induction and proof-only code

```blood
pub fn countdown(n: u8) -> u8
    ensures { r => r == 0u8 }
{
    let i = n
    while i > 0u8 @proof {
        invariant i <= n;
        decreases(math.nat(i));
    } {
        i -= 1u8
    }
    i
}
```

A loop needs each invariant at entry and again at every continuing edge.
The body starts from an arbitrary state satisfying the invariant and guard,
with changing values generalized. A false guard, break, return and propagated
failure each have their own continuation. The first changed component of a
`decreases(a, b)` tuple must decrease and the components must be defined
naturals. A recursive call needs a comparable decrease along the cycle.
A measure for one edge cannot establish a whole cycle if other edges are
missing. Partial correctness alone leaves termination open.

A local block can name an earlier version of logical state.

```blood
@proof {
    ghost k: math.nat = 0;
    snapshot start;
    set k = k + 1;
    assert k > old[start](k);
}
```

A snapshot must dominate each use. Only ghost locals may be set.
`ghost(x: T);` in a header and `@proof(value)` on a call express logical
parameters and actuals. Each observation needs a matching checked program
point. The entry encoder sees inputs before the first executable statement.

A `spec fn` defines a pure expression for proofs. A `lemma fn` has a proof
header and local proof steps. `apply name(args);` checks the actuals,
preconditions and the exact declaration evidence before making the lemma's
guarantees available to subsequent proof steps. Unsupported recursion,
unproved dependencies or unbounded enumeration can leave an application open.
A successful assertion cannot remove any executable path.

## Reading a result

Run `blood --json proof --list FILE` to inspect scope without solving. Then
run `blood --json proof --strict FILE` on the same saved revision. A complete
strict report covers the selected roots, concrete substitutions, target,
models, assumptions and dependencies. A concrete generic instance does
not prove the template. Recheck each target and specialization you use.
The solver looks for violations. Unsatisfiability establishes the encoded
obligation. A feasible concrete violation refutes it. A timeout, unknown
result or unavailable model leaves a gap.

* `set may change only ghost locals` means the target is an executable
  value or a different kind of binding.
* `unknown or duplicate failure row` means the exit list disagrees with the
  checked signature or repeats a type.
* `solver deadline expired` leaves the obligation open. Inspect its source
  and use `--explain MANIFEST/ID` to review assumptions before changing it.

An empty input domain or missing normal exit is reported separately.
A strict run exits 1 for unresolved or refuted work and 2 for tool or
configuration failure. Advisory success can include open obligations.
The [trust boundary](../compiler/smt/verification.md) includes the frontend,
lowering, ownership and effect facts, model correspondence, solver encoding
and solver. Assumptions about runtime primitives, allocation and imported
code need review. Unmodeled raw addresses, unresolved calls, unsupported
arithmetic, untracked mutation or missing progress arguments prevent a claim
about those behaviors. Native code generation and external systems require
separate assurance. See [implementation limits](../compiler/smt/README.md)
and [evidence invalidation](proof-maintenance.md).

## Editor protocol

A server advertising `experimental.bloodProof` accepts `blood/proof`.
Save all open documents first. Here is a start request for one file.

```json
{"jsonrpc":"2.0","id":7,"method":"blood/proof","params":{"textDocument":{"uri":"file:///w/a.blood","version":3},"operation":"start","ticket":""}}
```

Keep the returned string ticket. Send another request with a fresh RPC
identifier, the same document and ticket, and `operation` set to `poll`
or `cancel`. Poll while the status is `running`. A newer start replaces the
old job. Opening, saving, changing or closing a document invalidates it.
A late reply can return error -32801 or status `stale`. Standard
`$/cancelRequest` cancels an in-flight RPC. Use the ticket to cancel an
already acknowledged job. Polling consumes a terminal result.

Only `verified` denotes strict success. A completed result includes the
CLI JSON as text in `report`. Decode it and check scope before displaying
the verdict. Treat `counterexample` and `unresolved` as incomplete work.
Statuses `saveRequired`, `cancelled`, `stale`, `failed` and `unavailable`
confer no proof. Discard results on any intervening edits. The server
checks the selected path and saved buffers again at delivery. Changes to
closed files outside the editor require a fresh run.

The worker uses the running compiler, workspace and installed solvers.
The request supplies no command, flags or solver path. Each poll drains
bounded output. The worker has a 120-second command deadline and a 4 MiB
limit per stream. A failed capture never yields partial proof credit.
