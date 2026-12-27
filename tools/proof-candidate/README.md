# Evaluating a scalar implementation

The [example kernel](../../examples/last-common/src/kernel.blood) returns
the greatest common byte of two strictly increasing nonzero pairs, or zero.
Its first postcondition excludes invented keys. Two more require the result
to be at least as large as each matching key. These obligations cover all
admitted inputs. The separate oracle enumerates 784 pair combinations over
eight representative keys, including 1, 127, 128 and 255.

## Prepare and approve once

Use a trusted checkout, the verifier, Z3 and the corresponding sealed
standard library. On a POSIX host set `BLOOD`, `Z3` and `BLOOD_STD_STORE` to
absolute paths. Start in the repository root with a fresh scratch directory.

```sh
TRIAL=$(mktemp -d)
(cd tools/proof-candidate &&
  "$BLOOD" --db "$TRIAL/tool-db" test src/gates_tests.blood &&
  "$BLOOD" --db "$TRIAL/tool-db" build --dev proof_candidate.main -o "$TRIAL/eval")
"$TRIAL/eval" --prepare --source examples/last-common --out "$TRIAL/review" \
  --compiler "$BLOOD" --solver "$Z3" --store "$BLOOD_STD_STORE"
```

Preparation records the complete challenge in `review/challenge.json`.
Inspect its tool paths, package, reference, oracle, benchmark inputs and
the [proof policy](../../compiler/smt/proof_review.md) shown separately in
`review/inventory/review.json`. Check the target, exact root
`app.last_common`, solver, premises and obligations. Approval is a human
decision. Put the approved bytes, toolchain and runner under reviewer
control. Only the proposal file should be writable by the implementer.
Use the same approved file on every attempt.

## Evaluate and repair

Give the agent a copy of `src/kernel.blood`. Edit only the body. This
experiment accepts simple ASCII scalar expressions and statements with
balanced braces. It excludes directives, comments, quoted text and extra
declarations. A change to the header, oracle, corpus or proof configuration
requires a separate review.

```sh
cp examples/last-common/src/kernel.blood "$TRIAL/proposal.blood"
# Replace the body, then run from the trusted host.
"$TRIAL/eval" --reviewed "$TRIAL/review/challenge.json" \
  --source "$TRIAL/proposal.blood" --out "$TRIAL/attempt-1"
```

Try deleting the second assignment to `k` and its condition. A counterexample
appears in `proposal/proof.json` under the refuted goal's `inputs`. Reproduce
it against the nested join. For example, pairs `[1, 9]` and `[1, 9]` require
9 and the shortened body returns 1. Changing `0u8 < x` to `1u8 < x` is
refused before proving. A valid repair can return immediately on a high key.

```blood
{
    if y == a || y == b { y } else if x == a || x == b { x } else { 0u8 }
}
```

Use a new output directory on each run. The runner creates two clean
workspaces from the approved inputs. Both must pass `proof --compare
reviewed.json --strict` with matching proof environments and both must
execute the protected test without caching. Only then does `blood bench`
measure each implementation. Keep both directories with their command
arguments, status, standard error and JSON. A successful `timing.json`
compares median nanoseconds per batch of eight joins with checksum 523.
Repeat on a quiet host before claiming a speedup.

This runner trusts the operator, host, compiler, solver, standard library
and approved challenge. It does not authenticate the approved file or
isolate hostile native code. Run untrusted submissions on an isolated
worker with no credentials or write access to reviewer inputs. Keep the
runner and writable output separate from the candidate checkout.
