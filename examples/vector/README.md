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
