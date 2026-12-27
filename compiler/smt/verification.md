# Verification claims and evidence

> Status: normative — current linked BIR policy and requirements for wider guarantees.

## What the current report means

The [advisory encoder](README.md) asks whether a reached contract check can fail. The driver
inventories linked BIR checks first, including functions without clauses, unresolved safety
obligations, input domains, unsupported operations and exclusions. The encoder checks a
function's own postconditions and selected direct calls' preconditions, including some traps while
evaluating those preconditions. It follows bodies to a limit. It assumes no callee postconditions.
Other traps can end a path before a goal, including a trap inside a postcondition.

For a completed [report](../drive/profile/contracts.blood), a refutation gives exit 1.
The [strict policy](README.md#choosing-an-exit-policy) also rejects unresolved coverage,
additional premises, empty domains and functions without a successful exit. A verified local
dead branch is permissible. Invalid requests and unrecovered tool errors give exit 2. Listing
runs no solver. None of these results authorizes removing checks. The [deterministic BIR prover](../prove/README.md)
has its own rules and never consumes SMT verdicts. **The remaining sections specify future behavior.**

## What must be proved

Fix one function instance in one source snapshot, its reviewed specification, concrete type and
service bindings, target ABI, widths, overflow mode, runtime model and environment premises. Record
the requested claims and the evidence for each separately. Quantify over every admitted entry state
and execution, including permitted external outcomes and schedules. Observe calls, effects, visible
writes, cleanup, the exit kind and any returned value or error.

At each call the caller must establish valid representations, live borrows, ownership, refinements
and the ordered `requires` clauses. Each clause must evaluate safely and hold given the preceding
ones. The body may assume these facts. Public callers owe the same obligations. Unverified or
foreign entry requires boundary validation or a recorded premise. Malformed values lie outside the
typed domain. An [unread refinement](../check/sig/law.blood) cannot establish an empty domain or
validate a counterexample.

| Claim | Required proposition |
|---|---|
| Normal return | Whenever the body supplies a result after cleanup, each `ensures` evaluates safely and holds for that result and visible state. Assume only earlier clauses. |
| Safety for a named family | No execution reaches a trap in that family, including in calls, clauses or cleanup. |
| Failure policy | Every escaping typed failure has a permitted type, payload and final state. An empty allowance forbids failure. |
| Frame | Every visible write and effect on every path is permitted, including before failure. |
| Termination | Every admitted execution ends in finitely many steps, including callees, waits and cleanup. |

Partial correctness permits divergence. Total correctness requires termination and satisfaction of
the specified exit policies on every path. A promise of successful return for every input also
excludes failure, traps and interruption under the stated premises. Establish an inhabited input
domain separately. An intentionally empty API or one with no successful exit needs an explicit
policy and cannot earn a successful-return guarantee.

## Exits and cleanup

Follow [contract lowering](../check/contracts/requires.blood), [scope exits](../check/emit/flow.blood)
and [defer expansion](../check/emit/defer.blood). Preserve typed failure through lowering even when
the ABI encodes it as a return.

| Outcome | Treatment |
|---|---|
| Normal return | Run `defer` in reverse scope order before postconditions. A cleanup failure can replace the return. A returned `Result.Err` is still a value. |
| Typed failure | Unwind exited scopes through `defer` and `errdefer` in reverse order. The original failure wins over a cleanup failure. Follow handlers. An escaping failure skips postconditions. |
| Trap or panic | Stop the path and charge the relevant safety goal. Traps skip deferred actions. |
| Cooperative interruption | Follow the explicit interruption edge and its cleanup. [Interrupt lowering](../llvm/body/terminators.blood) drops owned slots and propagates interruption. Its ABI placeholder carries no result. |
| Divergence or indefinite blocking | No final cleanup is guaranteed. A termination claim fails. |
| External process termination | No cleanup guarantee. State any exclusion of external kills or machine failure as an environment premise. |

Classify every row in [`compiler.TRAPS`](../bir/types.blood), including rows without a BIR kind.
The [coverage test](verification_tests.blood) pins the zero-based indices below. Runtime trap
numbers start at one. Report the families actually covered. A missing model leaves a required
goal unresolved.

| Family | Codes and scope |
|---|---|
| Arithmetic | 0–2 cover checked overflow, division by zero and bad shifts. Ordinary clause arithmetic stays checked even in a wrapping body. |
| Access and representation | 3 and 9 cover bounds and UTF-8 boundaries. 16–19 cover empty reads, lifetime, release and view violations. |
| Contracts and assertions | 4, 5 and 8 cover preconditions, postconditions and assertions. |
| Resources | 6, 7, 10 and 14 cover arena exhaustion and step, allocation and copy budgets. |
| Host and scheduling | 11–13, 15 and 20 cover callback thread, host memory, depth and step limits, and detected deadlock. |

Model allocation and host failures by their actual exits. A heap allocation count does not bound
available bytes. State any assumed memory, stack capacity, host responsiveness, scheduling fairness
or absence of interruption on each dependent claim. Never infer those premises from a local bound.

## Trust and acceptance

Both modes rely on correct parsing, type and ownership facts, lowering to the analyzed BIR, target
and runtime models, encoding, simplification, solver answers, answer decoding and cache validation.
Source claims assume faithful lowering. Extending them to an executable assumes correct optimization,
code generation, linking, runtime and hardware. This evidence certifies neither the compiler nor
the binary. Ordinary checks, tests and builds require no external solver.

Strict success requires complete coverage and valid evidence for every requested claim and
dependency. Use one typed outcome per obligation for all displays and exit decisions. Keep the
strength of evidence and any additional premises separate from that outcome.

- **Proved** requires sound evidence excluding a violation. Verified dependencies for this build
  preserve an unconditional claim within the declared model. A trusted foreign contract makes it
  **conditional**, including transitively. Require explicit approval for each extra premise.
- **Unreachable** can discharge a local dead branch given an inhabited domain. Report an empty
  domain and absence of successful exits separately.
- **Refuted** requires a validated violation. A model relying on abstract behavior may identify
  a missing premise. Keep it distinct from a replayable input.
- **Unknown** preserves the reason, including unsupported semantics or timeout. It blocks strict
  success. Configuration and tool errors fail separately from violations.
- **Bounded** results state their limits. **Sampled** results state the cases tried. Neither
  discharges a universal claim.

## Acceptance cases

- With `lo < hi` over `u32`, `(lo + hi) / 2` satisfies `lo <= r && r < hi` on checked returns. At
  `2147483648, 2147483649` checked addition traps. Wrapping yields zero and violates the range.
- Returning the maximum `u32` with `ensures { r => r + 1 > r }` fails clause safety even if
  the body uses wrapping arithmetic.
- An infinite loop fails termination. An immediate permitted `fail` can terminate with no success.
  Contradictory requirements admit no input. Distinguish all three from a proved dead branch.
- Interrupt a call with a live owner and check its drop and outward interruption. Exceed an arena
  limit and charge resource safety. Neither path supplies a postcondition result.

The same claim, `lo <= midpoint(lo, hi) && midpoint(lo, hi) < hi` for a pure deterministic
midpoint and `lo < hi`, can carry different evidence.

| Basis for the range on return | Report |
|---|---|
| Callee verified for the selected build under the declared model | Proved within the model |
| Foreign callee assumed to satisfy the range | Conditional on the named foreign contract |
| Range observed for a set of input pairs | Sampled, universal claim unresolved |

None of these range statements establishes arithmetic safety by itself.
