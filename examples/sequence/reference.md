# Lower bound, binary search and intersection

Run these commands in this directory with the verification compiler and Z3 available.

```sh
blood test
blood proof --strict app.search_probe app.search_step app.search_finish
blood proof --strict app.merge_width app.merge_membership app.merge_order app.merge_finish
blood proof --list app.lower_bound app.binary_search app.intersection
```

The first two proof commands check [search](src/search.blood) and
[merge](src/intersection.blood) transitions over arbitrary u64 values.
They include the decision functions used by the [slice implementations](src/reference.blood)
and their [shared laws](README.md). Each probe represents one arbitrary
position or key. No fixed iteration count or slice length is used.

The last command inventories the executable wrappers. Lifting the
pointwise premises to all indices, connecting slice reads to their
ordering facts and proving that each vector push extends the output are
manual steps below. The wrappers have no whole-function proof here.
The results apply to these monomorphic algorithms. Library search with
a comparator and optimized containers require separate checks.

## Search

Use a nondecreasing input of length `n`. The lower bound is the unique cut
in `[0,n]` with `i < cut` exactly when `xs[i] < key` for every valid index.
Binary search returns the **first** matching index, or `n` on absence.

* Start with `lo = 0` and `hi = n`. All elements before `lo` are smaller
  than the key and all elements at or after `hi` are at least the key.
  Both excluded regions are empty.
* While `lo < hi`, `search_probe` places the pivot in `[lo,hi)`.
  For any valid index, nondecreasing order supplies both comparisons
  used by `search_step`. It calls `search_endpoint` on the same old bounds
  and checks that the new interval is contained in the old one, preserves
  both excluded regions and moves at least one endpoint inward. This
  strictly decreases the width. A qualifying pivot stays on the right.
* At zero width the two excluded regions cover the input. The cut can
  equal `n`, including for an empty input. Only a smaller cut authorizes
  reading the head. For every witness index, `search_finish` checks that
  a match implies success at or before that index and that the returned
  element matches. Its out-of-range case permits an empty slice.

## Intersection

Use strictly increasing inputs. The result must be strictly increasing
and contain exactly the keys present in both inputs.

* Initially the output is empty and both cursors are zero. For every key,
  membership in both original inputs equals membership in the output
  **or** in both remaining suffixes. Every emitted value must precede
  every remaining value. Both statements hold at entry.
* With two live heads, emit a common head once and consume each head
  no greater than its peer. `merge_membership` checks the membership
  identity for an arbitrary key, including those already emitted.
  `merge_order` checks an arbitrary old output value against the append
  and every retained head or tail value. The latter preserves the strict
  separation needed for the next step and rules out duplicate appends.
* `merge_width` checks cursor and output bounds, including room for an
  append. The bounded cursor pair strictly increases lexicographically,
  so the pair of remaining lengths strictly decreases.
  Neither their sum nor a successor of the maximum length is needed.
  When either suffix is empty, `merge_finish` gives both directions of
  the specification.

## Independent checks

The [tests](src/reference_tests.blood) check all 243 nondecreasing lists
with zero to two copies of each of five keys against every query, and all
1,024 pairs of subsets of those keys. They compare each result with a
direct scan or membership test. Separate cases exercise maximum words
and reject malformed inputs, invalid cuts, late matches, missing keys,
extra keys, duplicates and unordered results. This finite evidence leaves
the wrapper obligations open.

## Checked loops over two-cell arrays

The separate [array search](src/array_search.blood) and [array merge](src/array_merge.blood)
use the same algorithms with a physical capacity of two elements per
input. Their active lengths range from zero to two. The search input
may contain equal values. The merge inputs must be strictly increasing
within their active prefixes. Both functions declare these conditions
as executable preconditions.

```sh
blood proof --strict app.array_search app.array_merge
```

These obligations include loop entry, every continuation, descent,
indexed reads, writes and final postconditions on the actual returned
value. The search uses the same pivot read for both modes. In matching
mode a successful index points to the first occurrence and a missing
key returns the active length. In insertion mode every active element
is checked against its side of the cut.

For merge, result cell zero holds the count. Cells one through that
count are the strictly increasing output. The other cells are unspecified.
The probe is an arbitrary byte used only by the membership formulas.
This proves both membership directions for every key if all obligations
close. The array capacity remains part of each signature. It cannot
justify a proof over arbitrary slices or a growable vector.

## Arbitrary-length slice observations

Two additional clients bind logical observations to executable reads
of immutable byte slices. Their lengths must match the explicit length
parameters. No maximum length is proposed beyond the target ABI.

```sh
blood proof --strict app.slice_search app.slice_merge
```

[Slice search](src/slice_search.blood) returns three words. The first
is the lower bound, the second the first matching index and the third
the pivot of an observed inversion. Each uses the input length as its
missing sentinel. A supplied witness index selects the element whose
partition and membership facts must hold. If an observed pivot contradicts
those facts, the result must identify two actual reads out of order.
In nondecreasing input that diagnostic is impossible. The cut and match
then follow the same comparisons for every witness. Varying the witness
therefore covers every valid input position, including repeated keys.

[Slice merge](src/slice_merge.blood) streams two inputs and retains the
positions needed to check an arbitrary output ordinal `at` and an arbitrary
candidate pair `left`, `right`. Its returned cells have these meanings.

| Cell | Meaning |
| --- | --- |
| 0 | Number of emitted elements |
| 1, 2 | Left and right source positions of output `at`, when present |
| 3 | Left position of the preceding output, when both outputs exist |
| 4 | Output ordinal of a matching candidate pair |
| 5, 6 | Indices conflicting with the selected left or right position |
| 7 | Later left index conflicting with the previous output |

Cells 5 and 7 use the left length and cell 6 the right length when no
conflict was observed. Any reported conflict must compare actual cells
in the wrong order. For strictly increasing inputs those branches never
run. Cursor movement and output count are then independent of the chosen
observations. The proof requirements are that every selected output
comes from both inputs, that adjacent outputs increase and that each
matching pair has an ordinal below the count. Selecting that ordinal
must recover the pair. This checks the stream projection. Allocation,
growth and writes of the vector in `intersection` remain separate work.

For both clients a missing inversion report is specific to the chosen
witness. It does not establish that arbitrary input is sorted. The solver
retains coherence at every observed address. A positive exit witness
may use an actual zero-filled input. If that probe cannot establish an
exit, the question remains open. Symbolic slice elements alone never
supply a concrete counterexample.

## Mutable sort

Run `blood proof --strict app.sort_middle` to check the
[three-cell sort](src/sort.blood). It sorts cells 1 through 3 of a
five-byte array and returns the middle value. The two outside bytes may
hold arbitrary data. The frame forbids writing either byte, including a
write followed by restoration. A separate clause checks their final
values.

The order clause admits a constant result. The last clause also requires
a permutation of the three original positions. It chooses the original
position of the first output, then allows either order of the other two.
These six cases preserve the exact multiplicity of every byte. For
example, changing `[1, 1, 2]` to `[1, 2, 2]` preserves order and membership
but violates the permutation clause.

The [sort tests](src/sort_tests.blood) compare full byte histograms over
all 64 triples from four keys and sample the wider input domain with
`std.Tape`. The [sequence properties](src/sequence_properties_tests.blood)
compute expected positions from a scan and expected intersections from
the generator's inclusion choices. They check the wrappers, fixed arrays
and slice projections. Run them with `blood test` independently of Z3.
Finite checks and generated cases leave universal proof status unchanged.

## Word-sized observations

The slice encoder can keep an unsigned input, a selected cell or a
difference of two unsigned endpoints at machine precision. For a width
of `w`, the exact difference lies between `1 - 2^w` and `2^w - 1`.
Zero-extending the operands before subtracting in `w + 1` signed bits
therefore represents the full integer, including a negative result.
A negative result still fails the natural-number validity check.

The rewrite audit checks the low word and borrow against this widened
representation without assuming any input contract. It checks the
index conversion by extracting the low 64 bits of a widened u64.
Signed lifts, chained subtractions and other unbounded arithmetic retain
the integer fallback. Raw replay retains the original mixed integer and
bit-vector formulas. A successful bounded audit says nothing about
whether that separate replay finishes within its solver deadline.
