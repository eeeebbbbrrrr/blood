# Contract verification

`blood proof --list` shows scope. `blood proof --strict` requires fresh evidence
for selected code and linked dependencies. `blood check`, `blood test` and
`blood build` need no solver. Runtime checks stay in place.

## Prepare an offline toolchain

Use a trusted compiler with its matching `std-store`. Check `blood --version`
and `blood proof --help`. To build from source with a compatible seed, run

```sh
prefix=$(mktemp -d)
blood load --stage-only .
blood build --dev blood.drive.main -o "$prefix/blood"
BLOOD_TOOLCHAIN=local "$prefix/blood" build --std-store "$prefix/std-store"
export PATH="$prefix:$PATH"
export BLOOD_STD_STORE="$prefix/std-store"
```

Fetch dependencies before setting `BLOOD_OFFLINE=1`. Native tests need
the host toolchain. Copy `examples/interval` including `package.blood`
and `src/` outside the compiler workspace.

Install a solver separately for live proofs. The tested combination is Z3
4.16.0 on Apple Silicon macOS. Set `Z3` to the absolute path of its trusted
`z3` executable. Blood chooses options by executable name. It runs the tool
with your privileges. Verify the executable before running it.

On macOS and Linux, discovery tries `yices-smt2`, `bitwuzla`, `z3`, then
`cvc5` in eligible absolute PATH directories. It skips project and untrusted
paths. The other three backends are unqualified. Windows requires explicit
paths. `--solver "$Z3"` selects just that program and explicitly trusts it.
With a comma-separated list every program must resolve. Conflicting
definite replies cause a tool error.

## Check the interval example

Run these commands from the standalone package. The first three work
without a solver. The list shows the callers and the helpers they use.

```sh
blood check
blood test
blood --json proof --list app.shrink app.half
blood --json proof --strict --solver "$Z3" app.shrink app.half
```

The range promise proves that either search interval shrinks. Halving
needs a stronger promise about both widths. Try the caller that only
knows the range. Its advisory run exits 0 with an unresolved guarantee.
Its strict run deliberately exits 1.

```sh
blood proof --solver "$Z3" app.weak_half
blood proof --strict --solver "$Z3" app.weak_half
```

`--timeout-ms` sets 1–30,000 ms per attempt. Use the same value for `--review strict`
and `--strict --compare FILE`. Batches default to 1,000 ms and retries to 5,000.
Timeouts leave claims open.

| Outcome | Advisory | Strict |
|---|---|---|
| Complete evidence | 0 | 0 |
| Refuted obligation | 1 | 1 |
| Unresolved work, empty domain or missing successful exit | 0 | 1 |
| Invalid options, missing required solver or unrecovered tool fault | 2 | 2 |

A successful list reports unchecked work. `--list` and `--strict` exclude
each other. A timeout that stays unresolved counts as open work. A model
allowed by a weak promise can explain a gap without demonstrating an
execution of the helper.

## Editor requests

Save all buffers. Send `blood/proof` with `textDocument` (URI and version)
and `operation` set to `start`. Send `poll` or `cancel` with the returned
`ticket` and same document. Edits invalidate the run. Only `verified` means
strict success. Inspect the JSON in `report`.

## Inspect the claim

Roots default to the current directory. Choose files, directories,
packages or symbols, using `pkg:ns.symbol` for ambiguity. Use `--instance ID`
for a linked specialization. The target defaults to `BLOOD_NATIVE_TARGET`
or the host. Use `--target TRIPLE` to select another target. Repeat the
proof for each target you ship.

Read `target`, `snapshot`, `scope`, `premises`, `discharge` and the goals in
`defs` before interpreting a green report. Strict success covers the
reported obligations under the stated assumptions and relies on the
compiler and solver. It cannot establish arbitrary termination or verify
native code. Review excluded members and unsupported features.

To inspect one check offline, copy the report's `manifest` and the goal's
`id` into `MANIFEST` and `ID`. Keep the same roots, target and options.

```sh
blood proof --list --explain "$MANIFEST/$ID" app.shrink app.half
```

The exit code still covers the whole selection. `--json proof --replay`
can disclose source-derived SMT queries. Keep those reports private.

Use `--cache read` to reuse advisory results without writing, `off` to
bypass them or `refresh` to replace the proof cache.

## Optional pinned job

Run this job in the example on macOS arm64 with `shasum` and `mktemp`.
Use tools installed in trusted, read-only locations. Supply reviewed
SHA-256 pins for the exact compiler and matching standard library manifest
as `BLOOD_SHA256` and `SYSROOT_SHA256`. Set `BLOOD`, `BLOOD_STD_STORE` and
`Z3` to absolute paths. The Z3 pin below identifies the tested build.
Another build with the same version can have a different digest.

```sh
(
  set -eu
  export BLOOD_TOOLCHAIN=local BLOOD_OFFLINE=1 BLOOD_STD_STORE
  shasum -a 256 -c - <<PINS
$BLOOD_SHA256  $BLOOD
$SYSROOT_SHA256  $BLOOD_STD_STORE/sysroot.k2
edae32f9e37ea4b5bb35310d72f0e352d0dc07626cac4e9e30bc1ea9a5bc8efb  $Z3
PINS
  report=$(mktemp -d)/proof-report.json
  echo "$report"
  "$BLOOD" --json proof --strict --solver "$Z3" \
    --target aarch64-apple-darwin app.shrink app.half > "$report"
)
```

Save the report and exit status. Local selection keeps the compiler fixed.
`blood test compiler/prove/*_tests.blood` tests the deterministic verifier
without Z3. Run solver integration separately.
