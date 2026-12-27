# Copying into a committed prefix

Run these commands with a compiler that supports finite sequence contracts
and Z3 on the path. The last two commands intentionally fail.

```sh
blood test
blood proof --strict app.copy_end app.initialized app.protected app.forward app.backward app.compact app.move_right
blood proof --strict app.late_image
blood proof --strict app.one_too_many
```

[Range checks](src/ranges.blood) use `count <= limit - at` after checking
`at <= limit`. Choose the live length for a vector or slice copy. A buffer
append uses its capacity and must leave no uninitialized gap. Moving left
preserves each later read when copying forward. Moving right requires the
opposite traversal. Both order lemmas check arbitrary representable offsets.

[Compaction](src/compact.blood) checks a specific implementation against
entry values. After committing slot 0, the first move fills slots 1 to 3.
The second preserves this entire four-element prefix, fills slots 4 and 5,
and leaves the final two source slots untouched. The two moves have
different overlap patterns. Every guaranteed element refers to the original
input. The late snapshot counterexample reads slot 1 after overwriting it.

These fixed-array bodies use primitive byte loads and stores. Their proof
covers the assignments in these functions only.

## Standard library assumptions

The [copy model](../../compiler/check/contracts/logic/models/copy.blood)
checks initialized machine words and booleans. A caller must justify live
storage, exclusive mutation, item type, representable offsets and actual
capacity. A successful reserve must preserve the old prefix. For a shared
vector the logical destination is the writable copy after unsharing.

| Operation | Contract checked against the entry image |
|---|---|
| `Vec.copy_within`, `slice.copy_within` | Both intervals fit the live window. The length and every other element stay unchanged. |
| `slice.copy_from` | Disjoint windows share a consistent snapshot. The shorter length is returned and only those destination items change. |
| `buf.copy_from_slice`, `buf.copy_within` | The read fits the source prefix. The write starts at or before the old length, ends within capacity and extends the prefix when needed. |
| `Vec.append_copy` | A successful reserve and a bulk copy at the old end give the concatenation. |

The [differential tests](../../compiler/check/contracts/logic/models/copy_tests.blood)
compare real wrappers with these snapshots, including every legal move on
six words. The runtime premise is overlap-safe `buf_copy_bytes` on copyable
items, with no writes outside the destination. These tests target
[`std/vec.blood`](../../std/vec.blood) at Git blob `18cf4ae8058d5e6893dfe0d7d4afd4fe596c7e15`
and [`std/slice.blood`](../../std/slice.blood) at `67fa760f199a5ded91dd3e83211f9d1e61847cb9`.
They give no proof credit to opaque transfers, allocation or raw addresses.

The [binding tests](../../compiler/check/contracts/logic/models/bindings_tests.blood)
parse the vector, box and slice modules and check the complete declarations
for 29 model dependencies. When a declaration changes, review its failure
paths, initialization, overlap and ownership rules against the corresponding
model before updating its digest. A change elsewhere in the file leaves
the declaration unchanged. The tests reject duplicate declarations.

The [owner examples](src/owners.blood) exercise reserved capacity, prefix
growth and reuse of empty owner slots. The accompanying [native tests](src/owners_tests.blood)
compare the models with the public APIs. A matching digest is a review
check. Only discharged obligations count as proof.
