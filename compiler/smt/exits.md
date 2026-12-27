# Exit policies for Blood proofs

A successful `ensures` check describes the result if the function succeeds. It leaves open
which inputs may fail. Add an exit policy to require success, restrict typed failures or
check what a failing function did to a mutable argument.

Run `blood --json proof --list app.read` first. Review the linked member, its signature,
the failure rows and input names. Save the following policy in `read.exits` in the workspace.
This example assumes the first error has a `code` field and `log` is a mutable integer.

```blood
[
    Exits {
        member: "app.read",
        success: old(mode) > 0,
        errors: [
            Failure {
                variant: 1,
                when: old(mode) == 0,
                post: error.code == 9 && log == old(log),
                writes: []
            }
        ]
    }
]
```

Inspect the additional obligations with
`blood --json proof --list --exits read.exits app.read`. Use
`blood proof --strict --exits read.exits app.read` to check them. The optional file is proof
input only. It adds no runtime promises or checks and has no effect on ordinary compilation.

## Selecting members

The input is a nonempty list of `Exits` records in Blood data syntax. Each `member` must
match one linked name or exact member ID. To pin a declaration, add `signature` with the
`signature` string printed for that member by `--list`. A changed signature then invalidates
the selector. Use IDs for overloads and specializations. Repeated members, unknown fields,
ambiguous names, invalid variants, unsupported expressions and missing files are command
errors. A policy file must be valid UTF-8 in a regular file of up to 64 KiB. Use a normalized
workspace-relative path without symbolic links. The report's `exit_digest`, snapshot,
manifest and exit goal IDs bind the reviewed file contents before cache lookup.

## Success and failure

| Field | Meaning |
|---|---|
| `success: true` | Every admitted input must lead to a successful return. |
| `success: predicate` | Every admitted input satisfying the predicate must succeed. Inspect reachability separately for an impossible condition. |
| `errors: []` | No escaping typed failure is permitted. |
| `errors: [Failure { variant: 1 }, ...]` | Only the listed error rows are permitted. Each owes its own additional clauses. |
| `only_errors: true` | A successful return violates this claim. Supply a nonempty `errors` list and omit `success`. |

An omitted `errors` list leaves the declared failures unrestricted. An omitted `success`
adds no universal success claim. At least one policy field must be supplied. Without
`--exits`, the usual contract, safety, domain and successful-exit checks apply.

Use the linked failure ABI row, numbered from one. Row zero denotes success. Look up
`scope[].failure_rows` for each variant's owner identity and public field labels. Blood
orders error types by resolved definition hash, so source order cannot identify a row. Each row can
have a `when` condition on entry, a `post` condition on its own error payload and final state,
and a `writes` list of mutable parameter names. Omitted conditions are true and omitted
`writes` leaves writes unrestricted. An empty list forbids all writes through those
parameters on that outcome, even a write later undone. Permitting writes leaves the final
value subject to `post`. A write before an error, during cleanup or inside a supported
nested call counts. The postcondition reads the state after cleanup.

Use Boolean literals, `!`, `&&`, `||`, scalar parameters and comparisons on matching machine
types. Write decimal integers on the right of comparisons. In `success` and `when`, a parameter
denotes its entry value. In `post`, it denotes its final value. `old(x)` always selects the entry
value. In `post` only, `error.code` or `error.0` selects a scalar field of that row's error record.
The proof language excludes arbitrary calls, arithmetic, pointer dereferences and heap access.

## Reading the evidence

The successful-exit probe asks whether *some* admitted input succeeds. A success policy
also searches for any required input outside the successful paths. A program with one
success and many failures can pass the probe and fail the policy. An error-only function
can satisfy its error promises while still reporting `no-exit`. Strict mode continues to
reject that lack of a successful exit. A missing continuation, loop without a proven bound,
unknown write or unsupported effect cannot establish total success. A trap remains a
separate safety violation even where a typed failure would have been permitted.

## Checked service operations

Use the linked provider's member ID, or its unambiguous name and operation,
from `--list`. Each route identifies the selected service, provider, operation,
and read-only captures. The supported provider admits the whole declared scalar
domain. An extra entry condition, a mutable capture, an unbound requirement or
an opaque host effect prevents discharge. This rule does not authorize host access.

For `fn sample() -> u32 needs { Reading }`, a call under
`provide { First }` may prove the concrete specialization of `sample`.
Its inventory lists the required service in `arguments` and the chosen
layer and signature in `evidence`. This supports one stateless provider
with directly implemented operations and no further requirements.
The caller uses the wrapper's declared postconditions. The proof for
the wrapper must establish them from the selected operation guarantees.
Direct operation calls can also pass scalar captures by read-only view.

```blood
[
    Exits { member: "app.Time.read", observation: "clock" },
    Exits {
        member: "app.Device.store",
        post: returned.value == arg0,
        writes: [arg0],
        errors: [Failure { variant: 1, post: error.code == 9, writes: [arg0] }]
    }
]
```

Use `arg0`, `arg1`, and so on for the operation arguments in ABI order.
Continue numbering through the read-only captures after the explicit
arguments. The top-level `post` and `writes` apply only on success.
They must hold on the provider body before a caller can rely on them.
The example allows a write before failure as well. Use `writes: []` on a
particular outcome to forbid even a write that restores the original value.

For a read-only infallible scalar operation, `observation` accepts `"clock"`,
`"random"` or `"external"`. Each invocation has its own result subject to
the declared limits. Two unrestricted reads can differ. A counterexample
using these choices describes the environment model and cannot be replayed
as ordinary caller parameters. The environment may block, so a claim requiring
eventual success remains open. No ordering or probability law is implicit.

## Termination

Read `scope[].progress` for the planned loop checks and external dependencies.
Read `discharge[].progress` and `progress_blockers` for the outcome. A closed
proof of a postcondition can coexist with an unproved termination claim.

| Outcome | Meaning |
|---|---|
| `proved` | Every modeled execution on an admitted input terminates under the stated premises. It may end in a permitted typed failure. |
| `potential-divergence` | A cycle lacks a verified bound or a continuing edge lacks a descent proof. The program might still terminate. |
| `conditional` | A provider, callback, service or external operation still owes progress evidence. |
| `incomplete` | Other missing or failed checks prevent a termination proof. Check the individual goals, including the postconditions. |
| `unchecked` or `not-applicable` | The command listed the checks or the member is a declaration. |

The verifier checks each direct call against the linked implementation. A loop
measure cannot force a callback to return. A stalled peer blocks the entire
recursive group. Strict success and error-only policies require termination
over the whole admitted domain, even when the requested success predicate
covers only some inputs. The model assumes sufficient runtime resources.

The model relies on checked parameter bindings, field layouts, typed failure wrappers,
cleanup lowering and exclusive scalar mutable places in the linked BIR. Error rows refer to
that snapshot. Verify the reported error order and pin the signature when changing it could
invalidate a policy. Results rely on the same [compiler and solver assumptions](verification.md)
as other proofs.
