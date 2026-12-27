# Reviewing a proof policy

Pin the claims that an implementation has to meet before asking a contributor
to change its body. Choose the same working directory, roots, target and
solver on both runs. For example, from the [interval workspace](../../examples/interval/README.md)
with `Z3` set to a trusted executable, run the following command.

```sh
blood --json proof --review strict --solver "$Z3" app.midpoint > candidate.json
```

Check the exit status, inspect the result and compare the selected facts with
the declaration and its dependencies. Keep the approved policy in the
workspace as `reviewed.json`. Preserve it as a separate, reviewed input to the
build. Keep the original bytes. A corrupt policy or an ordinary result file is
refused. Never let a candidate replace the approved file automatically.

```sh
blood --json proof --compare reviewed.json --strict --solver "$Z3" app.midpoint
```

The first command emits an unsigned policy without solving. The second
compares the current inventory before it can reuse evidence or solve. Changing
a clause, frame, allowed failure, selected root, goal, tool or trust dependency
can require review. Unknown predicate implications also require review.
A mismatch exits 1 and reports the affected member, facet, old and new values.
For example, deleting an expected result can produce `result-relaxed` and
`goal-removed`. Treat both changes as reasons to inspect the candidate.

A body change preserving the policy can still refute the contract. Strict
verification recomputes the evidence. Check both the process exit code and
the JSON `status`. An inventory or advisory result never authorizes a strict
success. For an advisory policy, select `--review advisory`, then omit
`--strict` on the comparison.

For an implementation-only trial, follow the [scalar candidate workflow](../../tools/proof-candidate/README.md).

## Inspecting imported behavior

Each member lists its `models`. A modeled intrinsic uses the compiler's typed
rule with the listed target and runtime dependencies. The reviewed
`target_linux` rule is a trusted assumption. Check the target triple,
compiler digest and Boolean law in the candidate before approving it.
Only a matching strict comparison can use that assumption in a proof.
The report records the policy checksum in `model_review`. An ordinary
strict run still refuses the operation. A policy cannot supply new laws
or give a foreign function the authority of a builtin with the same name.

Package imports link to their provider by identity and promise. Inspect
`discharge[].imports` for the status of each model key. Verified requires
the current implementation and its dependencies to discharge. A conditional
result still depends on the provider. Opaque packages, indirect callbacks
and foreign calls remain unsupported. Their recorded signatures authorize
no assumptions about memory, reentry or effects.

For a public function, `entry_boundary` describes the runtime preconditions
and whether their markers match the typed declaration. A proof of known
callers leaves these checks in place for ordinary callers. Native exports
also retain the checks. Their external callers remain outside strict coverage.

## Keeping the evidence

Store each complete JSON report with its reviewed input, exact sources,
compiler and solver builds. Its receipt identifies the source and query
snapshot, requested target and options, compiler, solver identities, model,
resource limits, manifest and applicable policy. The checksum also covers
the observed status, guarantee, goals, verdicts and discharge dependencies.
A warm read issues a new receipt for that invocation. Checksums help detect
accidental substitution. They provide no authentication against a party
able to replace the report and the expected checksum together. Re-run the
comparison from trusted inputs when making a release decision.
