# Byte access and vector kernels

Run these commands here with the verification compiler and Z3 on PATH.

```sh
blood test
blood proof --strict app.unaligned app.little_endian app.continuation app.empty_endpoint
```

The [word and text examples](src/bytes.blood) operate on initialized
bytes. The supported word loads read four or eight bytes. Stores write
two, four or eight bytes. The lowest address holds the least significant
byte. Each operation allows byte alignment, checks the entire span before
access and preserves neighboring cells. A target with different byte
order, a typed reinterpretation or a stronger alignment requirement needs
a separate rule. No raw pointer or padding bytes are exposed.

The text proof tracks byte offsets into validated UTF-8 literals. In
`xé!`, the second byte of `é` is available to `byte` at offset two.
Starting or ending a text slice there violates the boundary check. Both
ends of the string admit an empty slice. A symbolic offset can select
from up to 64 literal bytes. Larger symbolic selections may remain
unresolved. Arbitrary text parameters and unchecked conversions are
outside this model.

## A bounded filter

```sh
blood proof --strict --timeout-ms 30000 app.filter app.observe
blood proof --strict app.selected app.advance app.remainder
```

The rank check can exceed the default five-second retry limit. The
first command allows 30 seconds per solver attempt, including checks
of the scalar fallback. Use the same bound for `--review strict` if
you compare against a saved policy. A timeout leaves the claim open.

The [filter](src/filter.blood) owns a 17-byte input and an active
length from 0 through 17. It keeps bytes strictly below a threshold.
The final result byte holds the count. The contract computes the rank
at each source position independently by summing earlier accepted
bytes. Every accepted value must occur at its exact rank in the output.
A second occurrence of a repeated value takes another position. A
consumer can read only the committed prefix.

Both choices of the Boolean selector must satisfy the same contract.
The fast path runs only when all 16 bytes are active. A portable u8x16
load reads 16 bytes with byte alignment, an unsigned comparison builds
a Boolean mask and bit i encodes lane i. The high 16 bits of the u32
mask are zero. Compression places each selected byte at its earlier
selection count and zeroes the remaining lanes. The store touches all
16 bytes even for the empty mask. A separate scalar step processes
position 16 once if active. Shorter inputs use the scalar path.
[Arithmetic checks](src/footprint.blood) also bound a full store,
the population count and a single scalar tail transition. No index
calculation depends on modular overflow.

The scope is this single block plus tail. An arbitrary number of
blocks would require an additional induction proof. The linked target
must support the little-endian model. The proof assumes a correct
lowering of portable operations, including the compiler's choice of
native instructions. It assumes no runtime CPU feature. Feature-gated
functions, CPU probes and unmodeled vector instructions such as
saturation, widening or arbitrary shuffles remain outside this profile.

## Measuring a checked build

```sh
BLOOD_CPU=generic blood build --release app.main -o /tmp/blood-filter-generic
/tmp/blood-filter-generic
BLOOD_CPU=native blood build --release app.main -o /tmp/blood-filter-native
/tmp/blood-filter-native
```

The [measurement entry](src/measure.blood) first checks the entire
output prefix against a scalar walk for all 65,536 masks. It then
alternates the two selector values over five repeats at 15, 16 and 17
bytes. At length 15 both selectors take the scalar path. An active mask
can be empty, clustered at either end, alternating or full. Each output
row gives trial, selector, length, input mask, selected count, iterations,
elapsed nanoseconds, heap allocations, heap bytes and checksum.

Pair results only within one binary, specification and check policy.
Compare identical masks and lengths and reject different counts or
checksums. Bytes per second are active length times iterations divided
by elapsed seconds. Include the runtime checks and the checksum in the
measurement. No timing or allocation bound is proved. To measure cold
and warm proof cost separately, repeat the same strict command with
one fresh database and retain both JSON reports and wall times. Strict
mode runs the solver again on the second invocation.
