# FFI, C ABI and WebAssembly

`extern service`, `@export`/`@c_fn` and `std.os.Libc` need `ffi: Ffi { symbols: [...] }` (exact or trailing `*`). List Obj-C selectors/classes, `"_Block_copy"` for `@objc_block`, and `"@indirect"` (never matched by `*`). `std.os.Libc` alone: `Ffi {}`. External FFI deps (even indirect) need `Dep { allow_ffi: true }` or a root `Grant { via, allow_ffi: true }`; list callbacks in `allow_callbacks`. With `allow_ffi`, `main` or tests can `provide` a direct dep's service without `ffi`.

C build: `Ffi.{common,macos,linux,windows}` `Link`s: `c_sources`, `include_dirs`, `c_flags`, `libs`, `lib_dirs`, `frameworks`, `ld_flags`. Native `ld_flags`: `-pthread`, `-Wl,-rpath,<dir>`, `-L<dir>` (no space; in-package like `vendor/lib`, or under `/usr/lib`, `/usr/local/lib` or `/opt/homebrew/lib`) plus `windows`: `-Wl,/SUBSYSTEM:WINDOWS` and `-Wl,/DELAYLOAD:<name>.dll` (bare ASCII basename, <=64 B; auto-links `delayimp`). On macOS, `-Wl,-rpath,@loader_path/lib` finds a shared lib in `lib/` beside the binary. Linux `$ORIGIN` refused.

## Imports: `extern service`

`extern service Name { fn op(p: T) -> R = "c_symbol"; }`

- `[T]`/`mut [T]` pass `(ptr, size_t)`. `@ptr` passes `T *` for both and `Option<[T]>` (`.None` = `NULL`).
- Flat `@repr(C)` structs/tagged enums pass as `const S *`, `mut` as `S *`, `move` by value. `@repr(transparent)` passes by value unless `mut`. Returns by value, including `@export`.
- Buffers free after last use, even in C. Extend to block end with `defer keep(v)` (`priv fn keep<T>(_v: T) {}`).
- `std.ffi.CStr` (NUL-terminated `const char *`): static `c"..."`. `from_str`/`from_bytes` need `std.mem.Arena`, fail `std.Malformed` on NUL.
- `fails { std.os.Errno }`: negative result fails with errno.
- `std.ffi.{Ptr, MutPtr}`: `from_raw`/`read`/`write`/arithmetic need `std.Unsafe` (local `ffi` only); `raw`/`null`/`is_null` don't. `CSize.from_u64`/`to_u64`.
- Handles (C ptrs/`@objc`/`@objc_super`; `@objc_class` no `Option`): `@repr(transparent) struct H { priv raw: u64 }` (`priv` required; `pkg/objc`, 1-`priv`-variant `u64` enum). `NULL`/`nil` traps `assertion_failed`; use `Option<H>`.
- `@objc_block("once"|"repeatable") fn mk(f: A -> R) -> objc.ObjcBlock<fn(A) -> R>` (`OnceBlock` for `"once"`, no `fails`): closure parameter, `fn(...)` type argument. Linear 64-bit Darwin heap block; release via `objc.block_release`/`once_block_release` (`BlockSys`, `DarwinBlockRuntime`); `"once"` traps on reuse. Captures copyable values (`"once"` also moves owned; no borrows/`mut`/`linear`/pinned/atomics/align>16); may run off-thread.

## Exports: `@export`, `@c_fn`

`@export("f") pub fn f(s: [u8], mut e: [u8]) -> i32`: non-generic, no `fails`, `needs` only non-`@indirect` `extern service`s. One without `needs` can wire `provide { L }` itself (nest `std.Unsafe` if needed), except in a fetched package. Only same-package `main`, tests or needs-free exports may call it; share code via a plain `fn`.

- `[T]`/`mut [T]`: `(ptr, size_t)`; `(NULL, 0)` empty, `(NULL, n>0)` traps; `mut` disjoint. No slice returns: `Ptr<u8>` + `mut u32`, or pack `u64`.
- Signal handlers need `@c_fn` with `signal_safe: true`.
- `NULL` for `CStr`, `std.ffi.{Ptr,MutPtr}` or a struct traps even on wasm32. Use `Option` for nullable pointers and `CStr`. Native libraries default to zero on trap (except `signal_safe`). Check `blood_last_trap_code()` immediately on that thread (0 = success).

## `abi.C`, `bind.Pack`

`@repr(C)` structs/unions and `@repr(C, uN|iN)` payload enums are ABI shapes. Union fields share offset 0: writing with inaccessible private fields/variants needs `std.Unsafe`.

```blood
@repr(C) @derive(abi.C, Copy)
pub struct Quad {
    rect: simd<f32, 4>
    color: u32
}
```

- `abi.C.c_decl(Option<Quad>.None)` -> C11. `abi.c_header("TYPES_H", [d1, d2])` joins declarations.
- `@derive(abi.C)` on non-generic `fn`/`extern service` -> `C_for_<name>() -> str` (`@export` name).
- `@derive(bind.Pack)`: `v.pack(mut out)`, `bind.reader(b)?`, `bind.Pack.unpack(b, mut r)?`, `bind.finished(b, r)?`.

## Builds

`blood build`:
- `PKG --emit cdylib --emit-header out.h -o libfoo.so` hides its runtime.
- `PKG --emit staticlib -o libfoo.a` for Apple arm64 or Linux x86-64/arm64 (glibc/musl, excludes Android).
- `app.tick --dev --emit dylib --state-type app.State -o tick.dylib` hot-reloads via `--export-rt`.
- Apple: `ios-arm64`, `ios-sim-arm64`, `maccatalyst-arm64`; `tvos`/`visionos`/`watchos` + `-arm64`/`-sim-arm64`. SDKs: `BLOOD_IOS_SDK`, `BLOOD_XROS_SIMULATOR_SDK`, etc.
- `--emit-header` roots `@export`s and declares `blood_thread_enter`/`leave`, `blood_last_trap_code`/`msg`, `blood_cdylib_last_trap`. Use distinct non-`blood` `--rt-prefix` names to hide `staticlib` internals.
- `--emit staticlib --host-trap` needs one thread and `void blood_host_trap(int32_t code, const char *msg)`. Use `longjmp` without skipping live Blood calls. Closure traps exit 101.

## WebAssembly

`blood build app.main --target wasm32-wasip1 -o app.wasm` (or `wasm32-unknown-unknown --emit cdylib`, `--export-memory`). 1 thread (`Tasks.width() == 1`; `PoolTasks` inline). WASI: `std.sys.Stdio` only. SIMD128 on (`BLOOD_CPU=-mno-simd128` off). `ld_flags`: `--allow-undefined`, `--export-memory`, `-L<dir>` (`-pthread`, `-Wl,-rpath,<dir>` native-only); else `BLOOD_WASM_LD`.

- Imports: `extern service` + `ffi.symbols`; `common: Link { ld_flags: ["--allow-undefined"] }` needs own package.
- Buffers: `[T]`/`mut [T]` or `Option<Ptr<T>>`/`MutPtr` + `CSize`. JS: `u32` signed (`x >>> 0`), `u64` `BigInt`; refresh views on `memory.grow`.
- `e.blood_alloc(n, 16) >>> 0` (0 fails), `e.blood_free(p, n)`. Call `__wasm_call_ctors()` once if exported.
- Host `bool`: pass `0`/`1` (`@export`/`@c_fn` & by-value unpadded 1-leaf record: bit 0; import/callback/`mut`: low byte != 0); narrow ints/enum tags cut to width.

`blood guide std`, `blood map --sig 'abi.*'`.
