# Scalar merge and split regions

Use the [reviewed domain and search contracts](README.md). The input
slices consist of strictly increasing u16 keys and have lengths at most
4096. An empty slice is valid. Indices and counts are u64. Run these
commands from this package with a matching compiler and standard library.

```sh
blood test
blood proof --strict --solver /path/to/z3 app.range_address app.range_step app.range_membership app.range_order app.range_finish app.range_store app.range_overwrite app.range_visible
blood proof --strict --solver /path/to/z3 app.split_pivot app.split_membership app.split_capacity app.split_cursor app.split_tail app.split_writes
```

## One range

The [range functions](src/ranges.blood) use relative input cursors
`i, j` and committed length `k`. At entry they are zero. Maintain
`k <= i <= n` and `k <= j <= m` and a strictly increasing committed
prefix below both remaining suffixes. For any key, membership in the
original intersection means precisely membership in the prefix or in
both suffixes. Initially the prefix is empty.

* While both cursors are live, `range_address` puts the next store in
  the reserved interval, even on a mismatch. A bound on the committed
  length alone would permit a store at the exclusive end.
* `range_step` checks the three comparisons, every successor and the
  strict decrease of the remaining length sum. Both cursors advance on
  equality. The sum is at most 8192 so checked arithmetic computes the
  exact natural measure throughout.
* `range_membership` uses arbitrary tail membership bits subject to
  strict input order. `range_order` checks an arbitrary earlier key and
  arbitrary remaining key, including a retained head. A discarded
  smaller head cannot equal any later key on the opposite side.
  `range_finish` eliminates the residual intersection on exhaustion.
* `range_store` describes one arbitrary initialized cell across a store.
  `range_overwrite` checks that a mismatch keeps the same destination
  and a later hit replaces the discarded word. Another mismatch simply
  repeats this argument. `range_visible` checks the visible prefix after
  truncation. Zero committed cells select the absent result.

## Split

The [split functions](src/split.blood) use the midpoint of the first
slice and the lower bound of its pivot in the second slice. Keys below
the pivot go left and equal keys go right. `split_pivot` rules out each
cross match. `split_membership` combines the two results in strict order.

`split_capacity` checks that each reserve is the smaller length of its
two inputs and their sum fits both original lengths. A zero reserve
leaves no live pair on that side. Translate cursors from absolute
positions with `split_cursor`. Subtract the reserved left capacity
from the absolute right output cursor to recover its committed count,
even if the left side emitted nothing.

Apply `split_tail` twice in the paired loop and once per iteration of
either remaining loop. `split_writes` checks disjointness at an arbitrary
cell for all four combinations of live ranges. The paired loop decreases
both measures. Each tail decreases its own measure with the other side
fixed. Moving the right prefix into the gap is a separate copy obligation.

## Evidence boundary

These functions check scalar steps and a pointwise storage model. Applying
them to [the kernel](../../pkg/bitmap/ops.blood) requires correspondence
between its reads, stores, control flow and these operands. The caller owes
strict order, the checked pivot partition and read-only input loans. The
output is a fresh, exclusive allocation. Successful `Vec.filled` initializes
every reserved cell before the mutable view is taken. The view ends
before shrinking or moving the vector. Reserving uninitialized space would
not satisfy this requirement. These library behaviors are assumptions of
the scalar argument.

An allocation failure traps and cannot be reported as an empty result.
The successful path alone supplies the initialized buffer. Runtime tests
observe an overwrite, untouched inputs, a discarded final write, and
boundary partitions. They complement the scalar proofs. They do not
verify the allocator, the native instruction selection or compaction.
