# Count comparisons in binary search

Run these commands here with a verifier build of Blood and a [configured solver](../../compiler/smt/README.md).

```sh
blood test
blood proof --list --search-bound app.lower
blood proof --strict --search-bound --timeout-ms 30000 --solver "$Z3" app.lower
```

Set `Z3` to the absolute path of the solver. The list command needs no solver.
Keep `--search-bound` on policy exports, comparisons and replays that include this claim.

## What strict success establishes

For a read-only byte slice of length `n`, [lower](src/search.blood) returns a
position in `[0, n]` and performs at most `bit_length(n)` unsigned byte
comparisons. Here `bit_length(0) = 0`. The bound is logarithmic in the length
and holds even on unsorted data. [The tests](src/search_tests.blood) check
insertion positions on sorted samples. The postcondition covers the range
of the result. It does not specify which side each element falls on.

The compiler checks the selected function's linked Blood intermediate
representation (BIR). Every path to a continuing edge must pay for exactly
one byte comparison. Entry and the last segment leading to a return cost
zero. Paths with different counts at a join are rejected. Each byte less-than
costs one. Index arithmetic, index comparisons and existing runtime guards
have no charge in this model.

The ordinary induction proves that a natural measure `B = hi - lo` is valid
and strictly decreases. Two additional checks connect the count to the input.

* At entry, `B <= n`.
* On every continuing edge, `2 * B_next <= B` in mathematical arithmetic.

For `k > 0` comparisons the measure before the last one is at least one by
strict descent. Applying the second inequality backwards gives
`2^(k - 1) <= n`, hence `k <= bit_length(n)`. The compiler widens lifted
64-bit differences to 65 signed bits and doubles in 66 bits to avoid overflow.

## What counts as storage

The model accepts one closed function with signature `([u8], u64, u8) -> u64`,
one loop and one natural measure. Only scalar values and a read-only input
view may be live. The compiler checks every BIR instruction against a list of
nonallocating operations. It excludes calls, including helpers whose return
contract says nothing about allocation. This establishes zero BIR heap
allocations and zero additional peak live heap bytes. The caller's input,
fixed registers and stack frames, backend behavior, runtime metadata and
elapsed time are outside this claim.

Replace the midpoint with `let mid = lo`. Ordinary strict verification
still checks termination, while the halving goal fails for a left endpoint
that advances by one in an interval of length three. A model at the
arbitrary loop head may be reported as unresolved. The verifier cannot
present that model as a concrete execution without a reachability witness.
