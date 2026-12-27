# A tour of strict verification

Use a compiler built from this branch, its matching standard library and a trusted Z3 executable on PATH. Start each section at the repository root. The examples use ordinary runtime contracts and proof clauses. A successful test run can still miss a contract violation.

## Find overflow before choosing an implementation

```sh
cd examples/contract-basics
blood test
blood proof --strict app.bad_midpoint
```

Both tests pass. The [bad midpoint](src/basics.blood) adds before dividing, so strict verification exits 1 at the checked addition. For example, 2147483648 and 2147483649 satisfy the entry condition but their sum exceeds the largest u32. A wrapping build would compute a different midpoint. The precise witness chosen by Z3 may vary.

```sh
cd examples/interval
blood proof --strict app.midpoint app.shrink app.half
```

The [repair](../interval/src/lib.blood) computes the distance first. The range guarantee suffices to prove the two possible widths in `shrink` decrease. A claim about halving also needs the two distance bounds supplied by `balanced`. Inspect `weak_half` in the same file to see what information a modular caller loses.

## Make construction carry a guarantee

```sh
cd examples/contract-basics
blood proof --strict app.level
blood proof --strict app.unchecked_level
```

The first command checks both bounds of the refined byte. The second exits 1 at the construction assertion. Removing the entry test would let the caller pass zero.

## Follow the search interval and the sort's writes

```sh
cd examples/sequence
blood proof --strict app.slice_search
blood proof --strict app.sort_middle
```

In [search](../sequence/src/slice_search.blood), choose an arbitrary witness position. On sorted inputs the inversion result cannot occur. The other results give the insertion point and the first equal key, with the length denoting absence. Check how each loop branch decreases the width.

In [sorting](../sequence/src/sort.blood), `modifies` lists three writable positions. The neighbors stay fixed. Compare the order clause with the final permutation clause. Replacing the three values with one repeated constant can satisfy order while losing an input. The entry snapshot keeps the earlier values available after assignments.

## Trace an optimized intersection

```sh
cd examples/bitmap
blood proof --strict app.compact_size app.compact_word app.compact_unread app.count_step app.count_join \
  app.range_address app.range_step app.range_membership app.range_order app.range_finish app.range_store app.range_overwrite app.range_visible \
  app.ordered_cut app.halve app.last app.gallop_start app.gallop_step app.gallop_finish \
  app.apart app.direction app.skew_step app.skew_member app.skew_end app.scratch_size \
  app.split_pivot app.split_membership app.split_capacity app.split_cursor app.split_tail app.split_writes
```

Start with the [reviewed implementation](../bitmap/README.md). A speculative store can write outside the committed prefix. Follow the [range proofs](../bitmap/ranges.md) to see how the next match overwrites that slot and how truncation hides it. Use the [coverage notes](../bitmap/coverage.md) for the split, overlap and count cases. This selection proved 215 obligations across 31 step functions in the reference run. Connecting these steps to the actual kernel also depends on the reviewed source and transition arguments. Other container pairings remain outside that scope.

## Read the result

Use `blood --json proof --list` to record the selected inventory without solving. Then run `blood --json proof --strict` with the same roots, target and policy. Review the assumptions, discharge status, source locations and any remaining goals. A refuted goal has a witness in its model. An unresolved obligation may need more information or time. Neither permits strict success. See the [support matrix](support.md) and [reference](../../docs/proof-reference.md).
