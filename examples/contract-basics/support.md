# What a green proof covers

The [tutorial](README.md) selects a closed group of bodies. Its result applies to the linked typed operations under the reported premises. The compiler, translation, checked library bindings, selected target rules and configured solvers remain trusted. A proof of source-level obligations does not verify the backend, generated machine code or the verifier itself.

## Where the evidence comes from

| Selection | Reference check | Limit |
| --- | --- | --- |
| Fixed-width arithmetic | Checked midpoint and a failing intermediate sum | Wrapping and trapping operations have different obligations |
| Refinements | Constructor checks for a bounded byte | Unrecognized refinements can prevent discharge |
| Call reasoning | Caller preconditions and callee promises | A weak summary can leave an otherwise true goal open |
| Immutable search | Arbitrary witness position, progress and insertion point | First match on sorted input, conditional on the stated assumptions |
| Mutation | Three-cell sort, unchanged neighbors and all permutations | Concrete shape and direct writes |
| Array intersection | 31 named scalar step functions | Source correspondence and the transition arguments remain separate |
| Services and imports | Selected scalar providers and model identities | Unsupported effects, opaque callbacks and unknown foreign calls stay open |
| ABI | Guarded public and foreign entry points | An external caller still has to pass the runtime check |
| Floating point | [Selected binary32 and binary64 operations](../../compiler/smt/README.md#query-format) | macOS arm64 and Linux x86-64 with the default nontrapping rounding environment. No NaN payload claims |
| Library providers | Linked declarations and matched current bodies | An opaque binary with the right symbol cannot discharge a provider |
| [Search costs](../search-cost/README.md) | Byte comparisons and additional BIR heap storage | Excludes elapsed time and backend allocation |
| [Protocol models](../../pkg/verify/README.md) | Selected handoff, shutdown, finite refinement and reservation invariants | Scheduler fairness and the completeness of a modeled state need separate justification |
| Optional optimization | No removal in the tutorial or ordinary proof commands | No solver verdict authorizes unchecked emission |

## Repeat the target check

From `examples/interval`, run the selected proof with an explicit target. Use the compiler and matching standard library that produced the reviewed build. The reference solver is Z3 4.16.0. Keep its complete path, version, digest, flags, the compiler identity and the returned JSON together.

```sh
blood --json proof --strict --target aarch64-apple-darwin app.shrink
```

| Target | Pointer bits | Scalar proof | Execution coverage in the reference run |
| --- | ---: | --- | --- |
| aarch64-apple-darwin | 64 | Yes | Ordinary and exported calls in development and release at levels 0 and 2 |
| x86_64-unknown-linux-gnu | 64 | Yes | No native execution claim |
| wasm32-unknown-unknown | 32 | Yes | No execution claim |
| wasm32-wasip1 | 32 | Yes | No execution claim |

The cross-target check uses a guarded unsigned caller. Repeat the command with the relevant triple and keep the receipts separate. A target change, a different implementation, or a change to the trusted environment can invalidate an earlier result. Review target-specific operations and every reachable feature path separately. No other target is covered by this table.

## Failure policy

An invalid caller can still trap at the original entry boundary. Typed errors reach their own exit rules. Success postconditions apply only on a successful return. A termination or environmental progress claim needs its own premises. Property tests, solver-free inventories and bounded model exploration leave proof obligations outstanding.

A solver error, timeout, disagreement or missing model never establishes a claim. Inspect `strict`, `ok`, the complete scope, assumptions, verdicts and discharge records. Strict failure may indicate a concrete violation, an unproved obligation or an infrastructure problem. The [guide](../../docs/guide/proof.md) gives exit codes, offline setup and the stale evidence policy.
