# Proving a caller and checking its dependencies

`blood --json proof --strict app.shrink` checks the selected function and its linked
dependencies. The caller may use each checked declaration within its visibility boundary.
The command does not remove any runtime check.

## What a caller can infer

```blood
pub fn midpoint(lo: u32, hi: u32) -> u32
    requires lo < hi
    ensures { value => lo <= value && value < hi }
{ lo + (hi - lo) / 2 }

pub fn shrink(lo: u32, hi: u32, right: bool) -> u32
    requires lo < hi
    ensures { width => width < hi - lo }
{
    let m = midpoint(lo, hi)
    if right { hi - (m + 1) } else { m - lo }
}
```

Both branches reduce the interval for every midpoint permitted by the contract.
Replacing the helper body with `{ lo }` preserves that argument. To establish the exact
formula at a call, add it to the helper's postconditions. A model that depends on an
arbitrary permitted return value leaves a check open. It cannot be replayed as an
execution of the current body.

## Reading the report

Each item in `scope[].calls` identifies the call instruction, callee, imported promise and
concrete body consulted for feasibility. The report records each dependency once per
call site. Its `discharge` array uses the same member IDs.

| Field | Meaning |
| --- | --- |
| `conditional` | The implementation's universal checks hold under its listed assumptions. |
| `feasible` | Required input and return witnesses exist, or the member is structurally trivial. |
| `closed` | All required checks and witnesses hold and every callee is discharged. |
| `outstanding` | Direct dependencies still missing evidence, in call order. |

Changing a body to `{ hi }` breaks the midpoint postcondition. A caller can retain a
conditional derivation, but strict verification must fail. Discharge proceeds from
leaves. Recursive groups cannot use each other's promises as independent evidence.

## Rechecking after an edit

In advisory mode the driver can reuse a caller's conditional solver batch when only
a callee implementation changes. The driver asks separately whether concrete calls
and a successful return are reachable. It validates the complete encoding before
splitting, keeps every entry assumption in both questions and checks that the
conditional batch reads no witness-only definitions. A changed executable path can
therefore require a new witness without repeating the conditional proof.

The caller records each direct promise, including applicable refinement laws and
error-write permissions. Concrete evidence also tracks the checked units, resolved
dispatch choices, substitutions, constant values and ownership facts on reachable
paths. The driver recomputes discharge over the selected implementations. A valid
local proof never discharges its provider. Strict runs bypass both proof caches.

## Entry and exit rules

1. Evaluate actual arguments once in ordinary Blood order. Save their values, including
   the initial state used by exit predicates. Substitute by parameter position.
2. Check each precondition in declaration order. The next clause assumes successful
   evaluation and truth of its predecessors. Arithmetic guards inside a precondition
   belong to the caller, even when the call's result is unused.
3. Construct a fresh symbolic result, an allowed typed outcome and fresh values for
   possibly changed slots. Apply success promises only on success. Apply a failure
   predicate and its write permissions only to its own variant. Owned slots can
   change locally. Only mutable arguments write back.
4. For whole-function success requirements, quantify over allowed choices at admitted
   calls. Invalid fresh values do not witness divergence. A trap before admission is
   still an obligation.
5. Use a separate bounded body walk for concrete feasibility. It contributes fresh
   definitions and witness queries only. Its assertions cannot constrain the caller's
   universal checks. Unavailable or incomplete evidence stays open. A depth limit
   never establishes a proof.

The current interface covers direct calls with supported machine integers, booleans,
unit and scalar typed-error payloads. A checked signature without clauses supplies no
additional logical facts. Disjoint scalar fields support mutable copy-out when
checked loan rows exclude overlap and escape. A framed caller must allow possible
writes to each mutable argument, even if the final value equals its input. A possible
write alone cannot establish a concrete counterexample. Unresolved projections,
unsupported contracts, imports, generic dispatch and unmodeled services stay open.
The driver also rejects mismatched signatures and stale proof inputs.
