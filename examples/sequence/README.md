# Sequence laws for search and merge

Use the verification compiler with Z3 on the path. Run the checks from
this directory. The first proof command checks all public laws reached
by these clients. The next two commands use abstract call results and
should leave the postcondition unresolved. The last three give concrete
counterexamples. All five negative checks exit with status 1.

```sh
blood test
blood proof --strict app.round_trip app.count_swap app.emit_equal app.partition_step app.merge_step app.disjoint app.same_index app.lower_done app.partition_unique app.extend_order
blood proof --strict app.duplicate_emit
blood proof --strict app.lose_repeat
blood proof --strict app.duplicated_count
blood proof --strict app.collapsed_count
blood proof --strict app.skip_equal
```

The [fixed array example](src/exchange.blood) also exercises the compiler's
finite sequence model. Run `blood proof --strict app.exchange` to prove
that swapping two middle positions preserves the disjoint prefix and
suffix and the count of an arbitrary key. Run
`blood proof --strict app.discard_repeat` to see a counterexample where
an overwritten key still occurs, but its count changes.

## Applying a law

The [contracts](src/laws.blood) quantify over arbitrary unsigned 64-bit
indices, lengths, keys and counts. Each function uses an arbitrary witness
for a pointwise property. Its caller must supply the corresponding ordering,
range and membership facts for the actual sequences. The laws do not
authorize an unchecked memory access or certify the caller's loop.

* Split a length `n` at `cut`. The prefix is `[0, cut)` and the suffix is
  `[cut, n)`. A suffix index is relative to the cut. Concatenation is
  defined when the lengths add without overflow. The inverse index maps
  and the pointwise value law establish equality when lengths match.
* For a nondecreasing input, a lower bound separates keys strictly below
  the needle from keys greater than or equal to it. The right step retains
  an equal pivot as a possible answer. The final cut identifies the first
  match, or the insertion point when absent. At the end there is no head
  to read. The uniqueness proof needs only the smaller candidate cut.
* For two strictly increasing inputs, instantiate the merge laws once
  per arbitrary key. Deleting a smaller head preserves membership in
  both directions. Equal heads contribute once, since neither tail can
  repeat the head. Strict extension keeps the result duplicate-free.
* Permutation compares occurrence counts for every probe. Adjacent
  exchanges preserve the count even when both values equal the probe.
  Equal membership alone would miss a lost repetition.

The [clients](src/compose.blood) import their helpers' public contracts.
The left search branch and both asymmetric merge steps share `extend_order`.
Both search helpers prove their new endpoint lies strictly inside the
discarded side. Separate logical clauses prove those endpoint bounds imply
a strict decrease in interval width without underflow.
A weaker postcondition can invalidate the client even with the same
helper body. The [negative cases](src/controls.blood) duplicate an output,
discard a repeated occurrence, or skip a qualifying pivot.

For a concrete finite observation the compiler's [model checks](../../compiler/check/contracts/logic/models/order.blood)
compare the full split, both membership directions and exact frequencies.
They reject incompatible element types. They supply no solver assumptions.
