# Checked arithmetic for interval searches

Run these commands here with the verification compiler and Z3 on the path.

```sh
blood test
blood proof --strict app.reserve32 app.reserve64
blood proof --strict app
```

The [32-bit](src/width32.blood) and [64-bit](src/width64.blood) functions use
unsigned machine arithmetic. An interval may be empty. Its upper endpoint
must be representable, so a half-open interval cannot include the largest
machine value. The reserve clients compose distance and doubling through
their public contracts. They require enough space for two copies.

The endpoint equation and subtraction check establish the exact machine
distance. The accompanying logical clause checks that subtracting ordered
endpoints in the source type agrees with subtracting their mathematical
values. For addition and doubling the logical clauses translate the cutoff
to a bound on the unbounded sum. These facts concern all input words at
the specified widths. No enumeration of word values is required.

A valid shift count alone permits high bits to be lost. The shift functions
also require that the input fit in the remaining bits. The power functions
prove both the selected position and the single-bit property.

[Machine conversions](src/conversions.blood) cover zero extension, sign
extension and range-checked inverses. The [logical round trips](src/lifts.blood)
use the same input ranges. To see why the upper bound matters, change
`4294967295u64` to `4294967296u64` in `narrow` and `exact_unsigned`, then run
`blood proof --strict app.narrow app.exact_unsigned`. The machine cast yields
zero at the new endpoint and the mathematical narrowing is undefined.
Removing the count bound in `power64` exposes a separate shift safety failure.
