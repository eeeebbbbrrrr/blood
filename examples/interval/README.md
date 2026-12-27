# What a midpoint contract proves

Run these commands here with Blood built from the verification branch and Z3 on the path.

```sh
blood check
blood test
blood proof --strict app.shrink app.half
blood proof --strict app.weak_half
```

The last command deliberately exits with status 1. Both midpoint helpers compute the same value. They publish different guarantees, and each caller must work for every permitted result.

## Removing one candidate

Start with a nonempty half-open interval `[lo, hi)`. A probe at `m` leaves either `[lo, m)` or `[m + 1, hi)`. The range promise `lo <= m && m < hi` ensures that the first interval has width at most `hi - lo - 1`. Since `m < hi`, the increment is safe and the second width has the same bound. This proves `shrink`.

The range promise also permits returning `lo`. With `lo = 3` and `hi = 7`, that choice leaves three elements on the right. Half the input has only two. The choice explains the open result for `weak_half` even though its concrete helper passes the tests. It is a counterexample to the sufficiency of the promise.

## Bounding both sides

`balanced` additionally promises that `m - lo` and `hi - m - 1` are each at most `(hi - lo) / 2`. This suffices for `half`. On an even width either central element works. Replace the body of `balanced` with `{ lo + (hi - lo - 1) / 2 }` to choose the other one. The caller still proves. Returning `lo` instead breaks the helper's extra promise and prevents strict success.

The [source](src/lib.blood) includes executable checks for singleton, odd, even and maximal widths. All arithmetic uses checked unsigned 32-bit operands. The precondition excludes an empty interval because no element can be selected there.
