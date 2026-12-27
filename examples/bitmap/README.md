# Array intersection and search

The reviewed code is in [ops.blood](../../pkg/bitmap/ops.blood) and
[container.blood](../../pkg/bitmap/container.blood). The [contract tests](../../pkg/bitmap/intersection_contract_tests.blood)
call the private functions in their original namespace. The isolated
[proof package](src/search.blood) expresses their search steps as
machine-width propositions.

## Reviewed domain

| Property | Value |
| --- | --- |
| Fork | eeeebbbbrrrr/blood |
| Source revision | `b86f4df057f44ffd57d6a22102d5ebd5114179f4` |
| Original bitmap tree | `a2232fa56a768b46e1028595607253f85ab90264` |
| ops.blood blob | `9e34df1ded2ad25faf3e027516de4c1181bad97a` |
| container.blood blob | `45fcde7ac4af9bd3eb667070e166901839356786` |
| Target | `aarch64-apple-darwin` |
| Entry points | `bitmap.array_and_array` and `bitmap.array_and_array_card` |
| Values | Unsigned 16-bit keys, unsigned 64-bit positions, unsigned 32-bit count |
| Implementation | Scalar array dispatch, including both skewed paths, split merge and compaction |

A present input array has between 1 and 4096 strictly increasing keys.
At the raw slice boundary either input can also be empty. Duplicate and
descending keys are outside the intersection contract even if an individual
search can handle them. A successful result is absent exactly when there
is no common key. Otherwise it is a nonempty, strictly increasing canonical
array with exactly the keys common to both inputs. Its length equals the
count-only result. No caller storage may change. Runtime checks, including
allocator traps, stay enabled. Allocation failure cannot justify returning
an empty result.

The independent oracle marks membership in the complete key space. It
counts each common key once and checks each output against that set.
Distinctness and equal cardinalities establish completeness. It rejects
wrong counts, wrong representations, omissions, extra keys and duplicates.

## Search argument

For a nondecreasing slice of length n and starting position pos in [0, n],
let cut be the first qualifying position in [pos, n), or n if there is none.
For any valid probe p in this suffix, the comparison at p is true exactly
when p is before cut. `ordered_cut` checks each discarded side against an
arbitrary observation using only the two order comparisons it needs.

* `lower_bound_u16` starts at base 0 with width n. The closed interval
  [base, base + width] contains cut. The pivot is readable when width
  exceeds one. `halve` preserves containment and decreases width even when
  an odd width retains the pivot. `last` gives the exact result when the
  remaining width is zero or one.
* `advance_until_u16` requires pos at most n before any early return.
  `gallop_start` separates the sentinel and a qualifying head from the
  first probe. On a continuing edge, hi is below cut and equals pos plus
  span. `gallop_step` shows that doubling is exact, the new lower endpoint
  is the previous hi and the distance to n falls after clamping. At exit,
  `gallop_finish` supplies the same interval as the binary refinement.
  A cut at the exclusive endpoint is valid.

These claims use a symbolic cut and explicit ordering premises. Applying
them to the actual loops also requires matching the control flow and
showing that each comparison reads the stated element of the same ordered
slice. The native differential tests exercise that correspondence on
boundary cases. They supply no universal proof of the linked kernels.

Run `blood test pkg/bitmap/intersection_contract_tests.blood` at the
repository root. Run `blood proof --strict --solver /path/to/z3 app`
from this example with the verification compiler and its matching sysroot.
