# Replay for one private unsigned division

The [direct shard API](../emit/direct/bucket.blood) accepts an optional
[DivisionGuard](../emit/direct/bucket/division.blood). Its default is `.Off`.
Ordinary builds, cached worker jobs and `blood proof` do not request this
optimization. The existing planning pass can independently prove some of
the same divisions. This experimental late rule applies only to a remaining
checked site on the direct macOS arm64 path. No solver answer, review
receipt or local cache record is an authorization.

## Using the compiler API

Use `.Reconstruct { unit, block, step }` to derive a fresh witness for one
zero-based BIR instruction in one private unit. A compiler client retaining
the final unit may use `blood.prove.guard_evidence` with its current direct
call count and pass the result as `.Replay { unit, evidence }`. The
[caller and callee tests](../emit/direct/guard_bucket_tests.blood) show
both cases. If evidence generation was interrupted, timed out or returned
no value, leave the request off. An empty or corrupted replay request
does not trigger reconstruction.

The shard computes eligibility again from current private membership,
direct calls among primary members and address references. Any raw
external leaf, duplicate member name or duplicate ID disqualifies the
shard. Only the emitter's private helpers perform this rewrite. It excludes
address-taken, exported, step-counted and externally callable bodies. The
count used by the checker does not change the backend's linkage, inlining
or buffer hints. No caller argument, service result or external promise
is assumed. Changing callers while preserving both privacy and the count
does not change this local arithmetic proposition.

## What is checked

[Replay](guard_replay.blood) reads exactly 44 bytes. The first three
little-endian u32 values identify the entry block, division instruction and
literal definition. A domain-separated digest binds these coordinates,
the direct site count and the packed final UnitInput. The unit includes
the body, register and type tables, ownership, dependencies, source and
target settings. The digest detects mismatches. The checker also derives
the following facts directly from the current unit.

1. The current body passes the mandatory structural, ownership and proof
   checks. Only the listed scalar operations and settings are eligible.
2. The selected instruction divides unsigned 32-bit values with a zero
   guard. Its divisor has one definition, an earlier nonzero u32 literal
   in the entry block. There is no incoming edge to that block.
3. The unit has no foreign or ordinary callee, attached leaf, typed failure
   or service requirement. No load, alias or mutable state can determine
   the divisor. Public contracts, callbacks, exports and mixed-mode
   boundaries receive no authority from this rule.

## Why the rewrite preserves behavior

Compare executions from the same machine state. Before the selected
instruction the operation and successor sequences are identical. A trap,
side effect or divergence before the division therefore occurs in both.
For a path reaching it, the unique earlier definition dominates the use
and its bits are in the interval from 1 to 4294967295. The zero edge is
impossible. Unsigned division has no signed-minimum overflow edge. Both
instructions compute the same unsigned quotient into the same register.
They leave memory and every other register unchanged. Thus the states
again agree before the following instruction. The suffix retains its
control flow, writes, cleanup, failure behavior, source origins and blame.
The argument also covers a suffix which never returns. It gives no
permission to delete predicate evaluation, inline a contract or remove a
different instruction.

[The transformation](../emit/direct/bucket/guard_removal.blood) changes only the selected
opcode on a private copy. Mandatory unit validation and independent
proof checking run again. On a missing premise or any rejected edit,
the original verified unit remains available. An invalid original cannot
reach this fallback. After inlining, specialization, configuration or
dependency changes, reconstruct from the actual final unit or retain
the guard. Evidence from an earlier representation cannot authorize
an edit to the new one.

This is a local reasoning argument with executable regression checks.
The compiler frontend, BIR validator, direct emitter, LLVM, runtime and
hardware remain trusted. A mechanized proof of the checker and verified
lowering to machine instructions are separate work. Enabling this rule
for another backend requires separate execution and code-generation
evidence.

## Measurements and decision

Keep this API opt-in. An Apple M4 Pro run with Apple Clang 17.0.0
compared default emission and explicit reconstruction on a two-function
shard. The numerator was a scalar parameter. The input set included
divisors 1, 3, the largest u32 and zero, an earlier checked addition,
a public entry and a stale request. The checked and selected variants
agreed across 338 executions at `-O0` and `-O3`, including 76 expected
trap exits. Four additional runs of an infinite continuation all entered
the loop and exceeded the 350 ms observation period. Neither version
of the loop acquired `willreturn` or `mustprogress`.

For division by 3, twelve alternating pairs gave median uncached
emission times of 296 and 431 microseconds per shard. The median
paired increase was 131 microseconds, ranging from 108 to 171.
Timings of the generated code varied in both directions. All seven
non-loop pairs produced byte-identical optimized object files. The
experiment shows no release-mode benefit on this target. It does
not support turning on the rewrite by default or projecting these
measurements onto a different program or machine.
