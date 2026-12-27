# Scalar array intersection coverage

The [domain](README.md) is two strictly increasing slices of at most
4096 unsigned 16-bit keys each. Empty inputs are legal here. A materialized
empty result is absent. Compare the
[private code](../../pkg/bitmap/ops.blood) with the corresponding step
functions. A proof of a step relies on establishing its hypotheses at
every use.

| Private entry point or path | Evidence | Remaining premises |
| --- | --- | --- |
| `lower_bound_u16`, `advance_until_u16` | [Cut and doubling rules](src/search.blood) | Sorted input and a legal starting position |
| `array_and_array`, `array_and_array_card` | [Endpoint and dispatch checks](src/skew.blood) | Input validity, length bound and the same operand order in both calls |
| `array_and_array_skewed`, `array_and_array_card_skewed` | [Search and append rules](src/skew.blood) | Lower-bound partition, scratch transfer and successful fresh allocation |
| Scalar materialization and counting loops | [One range](src/ranges.blood) | Stable input loans and exclusive initialized output |
| Both interleaved lanes and both tails | [Two ranges](src/split.blood) | Pivot cut and separated reserves |
| Compaction, length and count | [Final observations](src/finish.blood) | Pre-copy image, truncation, one visit per common key and disjoint partition |

## Dispatch and progress

Check for zero lengths before subtracting one or reading endpoints.
Strict separation rules out an arbitrary common key. Equality of the
touching endpoints still permits that key. The exact skew predicate is
`32 * small < large`. A length of 4096 shifted by five is 131072.
Either shift fits u64 and at most one direction qualifies.

On each small-side iteration the lower bound skips only keys strictly
below the current key. A later small key exceeds every skipped key.
If the search exhausts the large input, no further match is possible.
Otherwise the large head equals the small key or exceeds it. Only equality
emits and consumes that large key. In both cases the small side advances
and an arbitrary key's common membership is preserved. Starting from zero,
the emitted count never exceeds either consumed length. Every successful
append has a free cell. Up to and including 64 small keys, use the 64-cell
scratch image and copy exactly the committed prefix into an empty vector
with that capacity. Longer inputs reserve the small length and push.
An allocation trap has no normal continuation.

## Finish

Write `base` for the left reserve and `left` for its committed length.
The right count is its final cursor minus `base`. Both the source and
destination fit the initial length. When there is a gap and a nonempty
right result, the logical source at position `p >= left` is
`base + (p - left)`. It is read from the pre-copy image. A forward move
cannot overwrite a later unread cell. With no gap the source is already in
place. With no right output only the left prefix survives. Truncate to the
sum, omitting the container for zero. Neither the speculative tail nor a
gap is visible to the caller.

The [range proof](ranges.md) identifies membership in both directions.
Strict order gives one emission per common key. The count-only loop adds
one on exactly those matches. Hence both answers have the cardinality
of the same set, even where only the materializing loop partitions it.
Each prefix and the sum of the two disjoint final counts fit in 4096.
Neither u32 addition nor the conversion from u64 loses information.
All cursor increments follow a live read. Together with the search and
split bounds this excludes arithmetic wrap on the reviewed paths.

## Reproduce

Run these commands from the example with the matching compiler and sysroot.

```sh
blood proof --strict --solver /path/to/z3 app.apart app.direction app.skew_step app.skew_member app.skew_end app.scratch_size
blood proof --strict --solver /path/to/z3 app.compact_size app.compact_word app.compact_unread app.count_step app.count_join
```

Run `blood test pkg/bitmap/intersection_contract_tests.blood` from the
repository root for an independent membership table against the actual
private functions. It covers both input orders, empty and identical
inputs, the maximum key, threshold neighbors, empty halves and a move
that overlaps by 31 words. These are finite checks.

Scope ends at the scalar array paths above. The whole Roaring data type
also needs key alignment, the other container pairings, run encodings,
bitsets and cardinality accounting. No machine-code or vector lowering
claim follows from these checks.
