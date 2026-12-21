# kioto changelog

## Unreleased

### Fixed
- **`env::args` replaces `env_args()`.** The command line now comes from `env::args()`, and the C-side entry point that takes the raw `argc`/`argv` pair is `env::args::raw`, leaving no name in the package carrying an underscore. Examples and module documentation call the builtin by its new name.
- **Resource handles are public fields.** The handles of the channel, file, directory, socket, listener and process are public fields whose names say what they are, so a program that holds a handle can read the number behind it.
- **Number round-trip.** Floating-point text is written with the shortest text that reads back as the same number (e.g. `3.14159265` survives the trip instead of `3.14159`).
- **Directory listing.** `fs::list` is no longer quarantined; the test asserting the number and names of the entries is enabled again.

## [3.1.1] - 2026-12-04

### Changed
- **The public names are hierarchical.** Every public function and struct of
  the package is now spelled with `::` between the parts of its name, and no
  public name carries an underscore: `strings::from::i64` was `from_i64`,
  `fs::file::read` was `read_file`, and the crypto entry points say which
  half of the key pair they belong to. The rule is mechanical — each `_` of a
  name became `::` — so a name says which namespace it belongs to and a
  reader can find the rest of the family by the prefix. The declarations keep
  the `::`; the compiler normalizes a call to the dotted form it emits.
- **A secret key is borrowed, not consumed.** `secret::public` and
  `secret::sign` take the `SecretKey` by reference, and `public::verify`
  takes the `PublicKey` by reference, so the same key can derive a public
  key and sign, and a program can sign and verify in one run. Only
  `close` consumes the handle.
- **The status report is the version and the entry points.** `kioto::status()`
  answers with the version and one entry point per namespace, with a one-line
  help for each; `kioto::version()` returns the version on its own.
- **The platform calls come from `mire::pal`.** The modules that still named
  runtime platform symbols now reach the categories of the standard library's
  platform layer.
- **The categories are reached by their canonical path.** The short name of a
  module follows the order the modules were loaded in, and this package has
  modules of its own for `fs`, `proc` and `time`, so the path is the spelling
  that cannot mean the wrong body.
- **The manifest names the version it builds against.** The dependency carries
  `mire@2.1.5-beta`, and the lockfile says which version of the standard
  library the package was resolved against.
- **The package allowlist names the runtime symbols Kioto reaches**, so a
  project built in strict mode accepts the dependency without a wildcard for a
  family that no longer exists.

### Removed
- **`kioto::net::ws`.** The WebSocket module advertised frame encode/decode
  entry points that no runtime provides; the module is gone rather than left
  as a load-time failure.

### Fixed
- The public surface counts in the documentation match the exported modules.
- A stray test artefact is no longer tracked.

## [3.1.0] - 2026-11-12

### Added
- **`kioto::strings` byte construction** — binary-safe constructors, so strings
  can carry arbitrary bytes instead of stopping at the first NUL.
- **`math::trig`** — `sin cos tan asin acos atan atan2 degrees radians`, built
  in Mire on top of the existing float helpers.

### Changed
- **The platform layer moved into the Mire standard library.** Every module
  that used to call the `pal_*` symbols of the runtime calls `mire::pal`
  instead, and the runtime no longer carries a platform layer of its own. The
  public surface of Kioto is unchanged.
- **PAL access goes through typed handles.** `net` and `fs` no longer pass raw
  pointers across the runtime boundary; scalar handle bridges keep ownership
  inside the runtime.
- **Math functions that collided with builtins moved into the `::f64`
  namespace** (`math::trunc::f64`, `math::floor::f64`, `math::ceil::f64`,
  `math::round::f64`, and the same names under `math::float`). This replaces
  the earlier `_f64` suffix. `trig` gained local `floor`/`round`
  implementations so the module does not depend on the removed `rt_math_*`
  externs.
- **`math/owl.toml` exports were corrected** — duplicate entries caused a
  cyclic load; each namespace segment now maps to exactly one submodule.
- **Stale `.gitkeep` files removed** (26) now that every module directory has
  real sources.

### Removed
- **`kioto::json` and `kioto::toml`.** `ilogical::format` is the single owner
  of JSON and TOML in the ecosystem. Kioto no longer ships `modules/json`,
  `modules/toml` or their per-symbol suites, and drops the dependency on the
  C codecs.
- **The `kioto-fsw-empty` fixture**, a leftover empty directory.

### Fixed
- `kioto::status()` reports the real package version instead of the 2.x string.

## [3.0.0] — in development

The library is being rebuilt in place. The 2.x `core/` tree, the `compat-v2`
and `minimal-runtime` feature flags, and the `.mire` extension are all gone;
sources are now `modules/**/*.mr` behind a single `src/mod.mr` entry point.

### Changed
- **Layout reset** — the 2.x `core/` tree is replaced by `modules/`, one
  directory per module, each with its own `owl.toml` and `mod.mr`. `src/mod.mr`
  is the package entry and is the file that makes the library visible to a
  consumer, so a broken export or an unresolvable path fails inside the package
  instead of surfacing as a missing function in someone else's build.
- **All 12 non-math modules ported** from 2.x: `strings`, `time`, `fs`, `env`,
  `proc`, `async`, `mem`, `cpu`, `net`, `log`, `cli`, `crypto`.
- **Comments are English and `//` only** — `/! !/` is no longer accepted.
- **README is being refilled module by module**, each entry landing in the same
  commit as the real code for that module, rather than being written ahead of
  the implementation.

### Added — math, rebuilt without `rt_math_*`
- **Quick tier, 14 symbols** — `abs sign min max clamp floor ceil round trunc
  sum avg product minlist maxlist`, all computed in Mire. There is no
  `rt_math_*` extern and no `math.c` in the link, so the module works in a
  `runtime = "none"` build.
- **`math::consts`, 12 constants** — `pi tau e phi golden sqrt2 sqrt3 sqrt5
  ln2 ln10 log2e epsilon`, as the shortest decimal that round-trips to the
  correctly-rounded double. The tests assert the raw IEEE-754 bit patterns
  rather than a printed value, so a dropped digit fails instead of quietly
  shipping a slightly wrong constant.
- **`math::seq`, 6 functions** — `range between step`, ported from the v2
  externs `rt_math_range_i64` / `_between_` / `_step_`, plus `repeat take drop`
  which are new. All in Mire, no extern.
  The port keeps the half-open convention and the direction implied by the
  arguments, so `between(6 2)` counts *down* to `[6 5 4 3]` and
  `step(10 0 -1)` yields ten elements. A negative stride is a supported
  behaviour, not a degenerate input: the loop bound flips to `> end` so the
  walk terminates. Only a zero stride is empty.
  v2 could no longer be executed to compare against, because its C
  implementation has been removed from the runtime along with the rest of
  `rt_math_*`. The expected values were instead taken from a standalone
  transcript of the deleted C, compiled and run, and the two agree on all 19
  cases: 5 `range`, 6 `between` and 8 `step`. This matters because v2's own
  tests only ever counted upwards, so a port that refused negative strides
  would have passed everything v2 could throw at it while dropping documented
  behaviour. `tests/math/seq` folds those 19 transcripts into 13 cases, several
  of which assert more than one.

### Fixed
- **`trunc` ignored the sign below one** — the `|x| < 1` fast path returned
  `x`, so `trunc(-0.75)` came back as `-0.75`. It now returns zero for either
  sign. `floor`, `ceil` and `round` are all built on `trunc` and inherited the
  same wrong answer for every negative fraction.
- **`[exports]` in `modules/math/owl.toml`** listed the fourteen root helpers as
  exports, which is not what the table means: it maps a namespace segment to a
  submodule entry point, as `crypto` and `strings` already show. That mistake
  also declared `sum` twice, once as `mod.mr` and once as `sum/mod.mr`.

### Known gaps
- The list reductions take `vec[i64]` and return `f64`, because the standard
  library has no f64 element support at all (`vec::get` exists only for `i64`
  and `str`). This matches 2.x, where `sum_i64`, `mean`, `minlist` and `maxlist`
  were i64-based and only `fsum` and `prod` were genuinely f64. Restoring the
  f64 collections means teaching `mire::vec` about f64 first.
- `math::int`, `float`, `sum`, `stats`, `complex`, `decimal`, `random`,
  `power`, `trig`, `hyperbolic` and `special` are declared in the manifest and
  still to be written.
- **`cons` is currently not readable through a dotted path**, from a consumer or
  from the declaring module itself, so the constants ship as `pub fn` and
  module-internal limits have to be written as literals.
- **This package is a library** (`artifact = "shared"`), which until the
  compiler and owl both forced a test build to be an executable meant `owl test`
  reported every file `ok` without running a single assertion. Both sides now
  override the published artifact for a test build, and `mire test tests` and
  `owl test` agree.

## [2.5.1] — 2026-09-26 (proc::run submodule compatibility)

### Added
- **proc::run submodule** — Added compatibility layer `proc::run::{create, spawn, output, output_cwd, last_exit, read_line}` mirroring the previous flat API, so existing code using `proc::run::output` etc. continues to work.

### Fixed
- **Test suite compatibility** — Restored `proc::run::output`/`proc::run::spawn`/`proc::run::output_cwd`/`proc::run::last_exit`/`proc::run::read_line` used by kioto tests.

## [2.5.2] — 2026-09-26 (compat shim + feature flags)

### Added
- **Feature flags** in `meta.toml`:
  - `compat-v2` — enables `core/compat` shim re-exporting legacy flat API (`proc_run_output`, etc.).
  - `minimal-runtime` — disables heavy deps (libsodium, openssl) for tiny binaries.
- **Compatibility shim** `core/compat.mire` re-exports legacy flat proc API (`proc_run_output`, `proc_run_spawn`, …) and stubs for crypto.
- **Root module** `kioto/mod.mire` loads core modules and conditionally includes compat/minimal features.

### Changed
- `meta.toml` now declares `[features]` section.
- `core/compat.mire` added (guarded by `compat-v2`).
- `kioto/mod.mire` added as public entry point with conditional feature loading.

## [2.5.0] — 2026-09-22 (UDP loopback, crypto simplification, PAL socket constants fix)

### Added
- **UDP loopback support** — Kioto exposes connected UDP sockets and UDP
  listener datagrams through the PAL, while TCP retains its stream/listener
  accept model.
- **RFC 4648 validation** — Base64 decoding now rejects non-4-byte inputs,
  misplaced padding and data after terminal padding.
- **libsodium-backed crypto runtime** — `crypto::hash::sha256` and
  `crypto::hash::sha512` now call the runtime's libsodium binding instead of
  maintaining duplicate hash rounds in Mire. Ed25519 and secure random remain
  PAL-backed and therefore use the same native crypto boundary.
- **Crypto integration tests** — NIST SHA-256/SHA-512 vectors, Ed25519
  round-trip plus tampered-message rejection, and secure-random shape checks.
- **File-based crypto APIs** — `crypto::hash::sha256_file`/`sha512_file`,
  `crypto::encode::base64::file`, and `crypto::sign::ed25519::verify_file` /
  `pubkey_raw` now hash/sign/verify files directly through the runtime's
  binary-safe readers instead of loading them as text.
- **`fs::permission(path, mode)`** — applies an octal mode string through the
  new `pal_file_chmod` PAL capability.

### Changed
- **Crypto simplification** — `crypto` module no longer maintains duplicate
  SHA-256/SHA-512 implementations; delegates to libsodium via PAL.
- **PAL socket constants fix** — `PAL_SOCKET_TCP`/`PAL_SOCKET_UDP` constants
  moved to `_externs.mire` as `pub const` and accessed via `_externs::` prefix
  in `core/net/mod.mire`, resolving compiler visibility issues in nested
  functions.
- **Math library redesign** — `math` module now exposes 80+ functions directly
  under `math::` following POSIX/IEEE 754 naming conventions:
  - Constants: `pi`, `e`, `tau`, `inf`, `neg_inf`, `nan`, `epsilon`
  - Number-theoretic: `comb`, `factorial`, `gcd`, `isqrt`, `lcm`, `perm`, `abs`, `min`, `max`
  - Float manipulation: `ceil`, `floor`, `trunc`, `fabs`, `fmod`, `remainder`, `fma`, `copysign`, `frexp`, `ldexp`, `nextafter`, `ulp`, `modf`
  - Float classification: `isfinite`, `isinf`, `isnan`, `isclose`
  - Power/exponential/log: `sqrt`, `cbrt`, `pow`, `exp`, `exp2`, `expm1`, `log`, `log2`, `log10`, `log1p`
  - Trigonometric: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`
  - Hyperbolic: `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`
  - Angular: `degrees`, `radians`
  - Special: `erf`, `erfc`, `gamma`, `lgamma`
  - Summation: `hypot`, `fsum`, `prod`, `sumprod`, `dist`

### Removed
- `core/math/basic.mire` (merged into new submodules)
- `core/math/stats.mire` (merged into new submodules)
- Duplicate crypto implementations (SHA-256/SHA-512 now delegate to libsodium)

### Tests
- All 37 kioto tests pass (including UDP loopback/TCP rejection, crypto
  vectors, fs removal, channel round-trip and CLI parsing)
- Full ecosystem verification: MireData, stress, token, sdl, owl tool all build and test green
- UDP `connect` on port 0 is accepted (connectionless); the test now documents
  that only TCP performs a real handshake and rejects.

## [2.4.9] — 2026-09-17 (math modularization + full stdlib overhaul)

### Added
- **UDP loopback support** — Kioto exposes connected UDP sockets and UDP
  listener datagrams through the PAL, while TCP retains its stream/listener
  accept model.
- **RFC 4648 validation** — Base64 decoding now rejects non-4-byte inputs,
  misplaced padding and data after terminal padding.
- **libsodium-backed crypto runtime** — `crypto::hash::sha256` and
  `crypto::hash::sha512` now call the runtime's libsodium binding instead of
  maintaining duplicate hash rounds in Mire. Ed25519 and secure random remain
  PAL-backed and therefore use the same native crypto boundary.
- **Crypto integration tests** — NIST SHA-256/SHA-512 vectors, Ed25519
  round-trip plus tampered-message rejection, and secure-random shape checks.
- **File-based crypto APIs** — `crypto::hash::sha256_file`/`sha512_file`,
  `crypto::encode::base64::file`, and `crypto::sign::ed25519::verify_file` /
  `pubkey_raw` now hash/sign/verify files directly through the runtime's
  binary-safe readers instead of loading them as text.
- **`fs::permission(path, mode)`** — applies an octal mode string through the
  new `pal_file_chmod` PAL capability.
- **Complete math library redesign** — `math` module now exposes 80+ functions directly under `math::` following POSIX/IEEE 754 naming conventions:
  - Constants: `pi`, `e`, `tau`, `inf`, `neg_inf`, `nan`, `epsilon`
  - Number-theoretic: `comb`, `factorial`, `gcd`, `isqrt`, `lcm`, `perm`, `abs`, `min`, `max`
  - Float manipulation: `ceil`, `floor`, `trunc`, `fabs`, `fmod`, `remainder`, `fma`, `copysign`, `frexp`, `ldexp`, `nextafter`, `ulp`, `modf`
  - Float classification: `isfinite`, `isinf`, `isnan`, `isclose`
  - Power/exponential/log: `sqrt`, `cbrt`, `pow`, `exp`, `exp2`, `expm1`, `log`, `log2`, `log10`, `log1p`
  - Trigonometric: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`
  - Hyperbolic: `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`
  - Angular: `degrees`, `radians`
  - Special: `erf`, `erfc`, `gamma`, `lgamma`
  - Summation: `hypot`, `fsum`, `prod`, `sumprod`, `dist`
- **New C runtime functions** in `math.c`/`runtime.h` for all above operations
- **Internal modularization** — `math` now uses private submodules (`constants`, `number_theoretic`, `float`, `float_manip`, `power`, `sum`, `angle`, `trig`, `hyperbolic`, `special`) loaded by the orchestrator `mod.mire`
- **Unified `_externs.mire` pattern** applied to all major modules: `strings`, `fs`, `proc`, `net`, `async`, `cli`, `crypto/hash`, `math` — single source of truth for C extern declarations

### Changed
- `math::basic` and `math::stats` removed — their functions now accessible directly as `math::abs`, `math::sin`, `math::mean`, etc.
- `math` module structure: `complex`, `decimal`, `random` remain as structured submodules; all other functions flattened
- All core modules (`strings`, `fs`, `proc`, `net`, `async`, `cli`, `crypto/hash`, `math`) now declare `module` name and use `_externs.mire` for C FFI declarations
- Module exports updated in `core/math/owl.toml` to reflect new internal structure
- Build manifest updated to Avenys 4.x's `artifact = "shared"` spelling; Mire
  macro allowlisting expanded; integration test added for Mire's assertion macros

### Removed
- `core/math/basic.mire` (merged into new submodules)
- `core/math/stats.mire` (merged into new submodules)

### Tests
- All 37 kioto tests pass (including UDP loopback/TCP rejection, crypto
  vectors, fs removal, channel round-trip and CLI parsing)
- Full ecosystem verification: MireData, stress, token, sdl, owl tool all build and test green
- UDP `connect` on port 0 is accepted (connectionless); the test now documents
  that only TCP performs a real handshake and rejects.

## [2.4.8] — 2026-08-24 (fs::is_file + module declarations)

### Added
- **`fs::is_file(path)`** — checks whether a path is a regular file via the
  new `pal_fs_is_file` PAL primitive. Returns `bool`.

### Fixed
- All 9 submodules (`config`, `drawing`, `files`, `input`, `textops`,
  `themes`, `tiling`, `tree`, `ttf`) now declare their `module` name as the
  first line. Without this, constants like `DISPLAY_BLOCK`, `ACCENT_W`,
  `USE_TTF` were invisible to the compiler within their own module.

## [2.4.7] — 2026-08-06 (capability-based fs removal: remove / remove_all)

### Added
- **`fs::remove(path)`** — removes a single entry (file, symlink, or empty
  directory) via the new PAL capability primitive `pal_root_remove`. A symlink
  is unlinked, never followed; a non-empty directory fails with
  `PAL_ERR_NOT_EMPTY` (11).
- **`fs::remove_all(path)`** — recursively removes a file/symlink/dir tree.
  Recursion is composed in kioto over `pal_dir_open` + `pal_root_remove`;
  intermediate and trailing symlinks are never followed (the sandbox rejects
  them), so an external target a symlink points at is always left intact.
- **`fs::last_error()`** — returns the last PAL error code from a failed fs
  operation (0 = `PAL_ERR_OK`; 1 = `NOT_FOUND`, 2 = `PERMISSION`, 11 =
  `NOT_EMPTY`, ...). Read immediately after a failed call.

### Changed
- `core/fs/mod.mire` now declares `pal_root_remove`, `pal_fs_remove`, and
  `pal_last_error` externs. Removal no longer goes through shell helpers.
- Error-code fidelity: `pal_root_open` on a missing parent now reports
  `PAL_ERR_NOT_FOUND` (the PAL open-family dispatch maps errno instead of a
  hard-coded `PAL_ERR_IO`).

### Removed
- Nothing removed.

### Tests
- `tests/fs_remove.mire` — 10 tests covering single-entry removal, missing /
  non-empty failures with exact error codes, nested `remove_all`, and four
  symlink-escape adversarial cases (external targets verified intact).
## [2.4.6] — 2026-08-05 (shell migration: proc::run::shell removed)

### Removed
- **`proc::run::shell` removed**: the last Mire surface that invoked a shell
  (`/bin/sh -c`) is gone. All process launching is now argv-safe (`fork`+`execvp`).
  Replaced by:
  - `proc::run::output_cwd(cmd, args, cwd, merge_err)` — argv capture with
    optional working directory and stderr merge.
  - `proc::run::last_exit()` — exit code of the last capture.
  - `proc::run::read_line()` — reads the controlling terminal directly (no
    subprocess; returns `"y"` in non-interactive contexts).

### Changed
- **`PAL_ALLOW_LEGACY_SHELL` default flipped to `0`** in avenys `pal.h`.
  The runtime shell functions (`pal_proc_system`, `pal_proc_capture*`,
  `rt_proc_capture_output`) are compiled out by default.
- **kioto `core/proc/mod.mire`**: removed `proc::run::shell` and its
  `rt_proc_capture_output` extern; added `rt_proc_capture_argv2`,
  `rt_proc_last_exit`, `rt_read_tty` externs and the `output_cwd`,
  `last_exit`, `read_line` APIs.
- `meta.toml` bumped to 2.4.6 with `language = "mire avenys v3.24.26"`.

## [2.4.5] — 2026-08-05 (.method() syntax tests + strict security mode)

### Added
- `tests/collections_method.mire`: regression tests for `.method()` syntax on vec, map, and str collections (`test_vec_method_syntax`, `test_vec_get_method`, `test_map_method_syntax`, `test_str_method_syntax`).

### Changed
- **Manifest enables `mode = "strict"`** (`owl.toml` `[security]`): kioto's externs are the PAL and runtime bridges (`pal_*`, `rt_*`), allowlisted with `externs = ["rt_*", "pal_*"]` and `extern_libs = ["c"]`. mire is trusted at the `macros` tier (`deps = { mire = "macros" }`) so `assert!`/`dbg!` auto-scope into kioto's tests/code. `meta.toml` bumped to 2.4.5 with `language = "mire avenys v3.24.24"`.

## [2.4.4] — 2026-08-01 (parent/child namespace refactor)

### Changed

- **All core modules adopt the `mire` parent/child namespace pattern**: a parent
  function groups variant functions inside (`strings::from::i64`, `proc::run::output`).
  Internal calls to sibling child functions require the full module path
  (e.g. `fs::path::name(path)` inside `path::ext`).
- `strings::from::bool` now takes `:bool` (was `:i64`), matching `mire::str` semantics.
- `env::get` renamed to `env::var`.
- `fs`: path ops grouped under `path::` (`join`/`dir`/`name`/`ext`), handles under
  `root::`/`dir::`/`file::` (`file::open::read`, `file::read`, `dir::next`, ...).
- `async`: channels grouped under `channel::`, task helpers under `task::`.
- `proc`: launching variants under `run::` (`create`/`spawn`/`output`/`shell`),
  streams under `stream::` (`input`/`output`/`error`).
- `time`: `now_ms`/`now_ns` become `now::ms`/`now::ns`.
- `net`: sockets under `socket::`, listeners under `listener::`.
- `crypto::sign::ed25519`: grouped into `secret::` (`new`/`public`/`sign`/`close`)
  and `public::` (`verify`/`close`).
- `log` no longer dereferences `&str` parameters (`"[INFO] " + msg`).
- `README.md` tables and `tests/pal_v4_smoke.mire` updated to the new names.

## [2.4.4+fixes] — 2026-08-01 (implementation hardening)

### Fixed

- **`fs::read` memory safety**: `pal_fs_read_file` returned a raw `malloc` buffer
  that the runtime cannot free (leak) and could return string literals (dangling
  risk on free). Added `rt_fs_read_bytes` bridge in `runtime/helpers.c` that
  reads through `rt_read_bytes` and copies into runtime-managed storage;
  `fs::read` now returns an owned `str` (was `&str`).
- **`math::complex::div`**: division by zero on the denominator now returns
  `zero()` instead of `inf`/`nan`.
- **`cli::parse`**: replaced builtin `len(*raw)` with `vec::len(raw)` (builtin
  `len` returns 1 on vectors, silently truncating args) and fixed the `--flag`
  slice to use `len - 2` instead of the full string length.

### Added

- `tests/pal_v4_smoke.mire`: `test_fs_read_managed`, `test_complex_div_zero`,
  `test_cli_parse_flags`.


## [2.4.3] — 2026-08-01 (collections migrated to mire::vec / mire::map)

### Removed

- **`core/lists` and `core/dicts` modules deleted**. kioto no longer manages
  syntax/types for collections — that belongs to the `mire` compiler stdlib.
  Consumers migrate to `mire::vec` (push/get/set/len/index/contains/sort/...) and
  `mire::map` (get/set/has/keys/values/remove/merge/...). `code/mod.mire` no longer
  exports them and `owl.toml` drops the `lists`/`dicts` `[exports]` entries.

### Changed

- `core/cli/mod.mire` now depends on `mire::vec` (`vec::get::str`, `vec::len`).
- `core/crypto/encode/{hex,base64}.mire`, `core/crypto/hash/{sha256,sha512}.mire`,
  and `core/crypto/random/secure.mire` migrated from `rt_lists_*`/`lists::*` to
  `mire::vec` operations (`vec::push::i64`, `vec::get::i64`, `vec::len`).
- `tests/pal_v4_smoke.mire` updated to exercise `mire::vec`/`mire::map` directly.
- `owl.toml` gains `[dependencies] mire = { path = "../mire" }`.
- README rewritten to document the real kioto surface (fs/env/proc/async/mem/
  crypto/ed25519 handle APIs) and to point collections at `mire::vec`/`mire::map`.

## [2.4.2] — 2026-07-31 (async Task + proc.shell)

### Added

- **`core/async/mod.mire`**: `Task` struct with `ready()`, `value()`, `spawn()`,
  `wait()` — async task/future pattern and process spawn via PAL.
- **`core/proc/mod.mire`**: `shell(cmd)` — captures command output via PAL-based
  `proc_shell` with managed memory.

## [2.4.1] — 2026-07-28 (PAL v4 surface cleanup)

### Changed

- Consolidated `strings` into one module using the nested namespace pattern used by `mire/core/str`.
- Removed obsolete v3/TLS/network, terminal, GPU, CPU-counter, shell, and tagged-string module surfaces that had no current PAL implementation.
- Updated filesystem, process, time, and networking documentation to describe real PAL v4 handles and operations.
- Replaced the legacy `rt_lists_set_i64` declaration with the current `rt_list_set_i64` runtime symbol.
- Replaced the removed legacy tests with PAL v4 integration smoke tests and added
  `scripts/verify.sh` for repeatable module, entrypoint, and test checks.

## [2.4.0] — 2026-07-27 (PAL v4 ABI & Kioto proc/fs Fixes)

### Fixed

- **PAL slot table recycling**: `pal_core_reserve` now uses `in_use` flag for the
  free list (no more generation wraparound ABA bugs). `pal_core_release` clears
  `in_use` without resetting `generation`.
- **`pal_core_validate(slot, generation, type)`** — new canonical handle validity
  check wired up in all 30+ dispatch functions. Detects stale/released handles.
- **`pal_dir_next` ABI mismatch fixed** (memory corruption): C returns 259-byte
  struct by value (needs hidden pointer on x86-64 SysV). Added `pal_dir_next_into`
  and `pal_dir_next_name` helpers. Updated Kioto `fs.mod.mire` extern to use
  `pal_dir_next_name(dir, out_buf, cap)`.
- **`proc.spawn` no longer uses shell**: now builds proper `argv` via
  `rt_build_argv(cmd, args)` and uses `pal_proc_create` + `pal_proc_wait`.
  Returns exit code `i64` directly. No `system()` call.
- **`proc.wait` fixed**: uses `pal_proc_wait(handle)` (handle-based) instead of
  the broken `pal_proc_wait_pid(handle)` (was passing PAL handle as raw PID).
- **`pal_proc_create ABI mismatch fixed**: Kioto declared `argv :&str` (single
  `const char *`) but C expects `const char **`. Added `rt_build_argv` runtime
  helper to marshal `vec[str]` → `char **argv` with NULL sentinel.
- **Kioto `fs.mod.mire`**: replaced broken builtins `concat(a,b)` and
  `substr(s,i,n)` with `rt_string_concat` and `rt_strings_substr`.
- **MIR lowerer protection**: added `"concat"` and `"substr"` to `builtin_names`
  in `lower/mod.rs` to prevent shadowing by `lists.concat` when `load kioto`
  imports all modules.
- **Dead code**: removed unused `g_proc_buf[65536]` and dead `pal_slot_t *s` in
  `pal_dispatch.c`.
- **Test fixes**: `pal_proc_spawn_wait_exit_code` → `pal_proc_spawn_exit_code`
  (simplified, tests blocking spawn directly).

### Changed

- Kioto minimum Avenys version: v3.x compatible

## [2.3.2] — 2026-07-18

### Changed

- **`proc` module cleanup:** Removed the self-referential
  `load kioto::proc::spawn`; declared `pal_proc_spawn` and `rt_vec_get_str`
  externs directly. Renamed `build_cmd` → `pub fn join_cmd` and switched
  string-vector indexing from `lists::get` to `rt_vec_get_str` for correct
  element access.
- **`decimal` module:** Added `load kioto::math::basic` and made `pow10`
  `pub` so it can be reused by other modules.
- **`cpu` module:** Dropped a duplicate/blank `load kioto::cpu::elapsed`
  import.

## [2.3.1] — 2026-07-17

### Docs

- **`lists::set` is the correct workaround for the `vec[i64]` bug**: Avenys's
  native index assignment (`set vec at idx = val`) silently corrupts dynamic
  vectors (later reads return wrong/shifted values). Reproduced on
  Avenys/Mire v3.15–3.16 and documented in
  `avenys/docs/VEC_INDEXED_ASSIGN_BUG.md`.
  `lists::set(list, idx, val)` routes to `rt_lists_set_i64` (C runtime)
  and writes the correct slot without corrupting the vector. Any kioto code
  that writes to `vec[]` by index must use `lists::set`, not native syntax.

## [2.3.0] — 2026-07-15

Version bump. Built and tested against Avenys / Mire v3.14.x.

Known issue (compiler-side, not kioto): `tests/math_complex.mire` fails to
compile because negative float literals (`-2.0`) are not lexed — tracked in
avenys at `../avenys/benchmarks/NEGATIVE_LITERALS.md`. The rest of the kioto
suite (74 tests) passes at both `-O0` and `-O3`.

## 2.2.0 — 2026-07-09

### New: SHA-512

SHA-512 hash implementation per FIPS 180-4:
- 80 rounds, 128-byte blocks, 64-bit words
- Tested against NIST vectors (empty string, "abc", 128-char length check)
- Uses same internal structure as SHA-256 with 64-bit constants

Implementation note: K constants (80 × 64-bit values) are currently
built via `rt_lists_push_i64()` instead of a list literal. The underlying
compiler bug (negative integer literal lexing in lists, Avenys <3.12.5)
is now fixed — the workaround is retained for backward compatibility
but is no longer required with Avenys ≥3.12.5.

### Fixed

- **Ed25519**: real pid from `proc::run()` passed to `proc::wait()`, error
  checking via `fs::exists+size`, verify uses exit code wrapper instead of
  parsing stdout, `generate_sk/generate_pk` validate output files,
  `cleanup_keys` uses `strings::len` (was bare `len`), `uid()` helper restored
- **Base64**: `char_value` refactored from 74-line if-chain to 5-line
  `strings::index`, full -1 sentinel validation for all v0-v3 with proper
  pad-aware checking
- **Hex**: `hex_val` returns -1 for invalid chars (was 0), `decode()` validates
  hi/lo for -1 sentinel
- **SHA-256**: uses `rt_lists_push_i64` for integer list operations
  (was routing through `rt_lists_push_ptr` causing segfaults)

### New APIs

- `fs::read_bytes(path)` — binary-safe file read via `rt_read_bytes` C runtime
  function. Returns managed string with correct byte length (no strlen).
- `fs::write_bytes(path, data, len)` — writes exact byte count via
  `pal_fs_write_bytes`
- `rt_hex_to_file(path, hex)` — C function decodes hex string to raw bytes

### Dependencies

Crypto module now has zero external binary conversion dependencies.
Only required system tools: `od` (coreutils, universal) and `openssl`.

### Tests

76/76 tests pass: SHA-256 (5), SHA-512 (3), Base64 (7), Hex (3), Ed25519 (2),
CSPRNG (3), bitwise (6), integration (1).

## 2.1.0 — 2026-07-09

### New: crypto module (73/73 tests)

Complete cryptographic module:

- **crypto::hash::sha256**: Full SHA-256 per FIPS 180-4, tested against NIST vectors (empty, "abc", "hello world", multiblock, 1000-char).
- **crypto::encode::hex**: Hex encode (`vec[i64]` → `str`) and decode (`str` → `vec[i64]`) with round-trip tests.
- **crypto::encode::base64**: Base64 encode/decode per RFC 4648 with full test vector coverage.
- **crypto::random::secure**: CSPRNG via `/dev/urandom` (bytes, seed, i64) using `od` (coreutils).
- **crypto::sign::ed25519**: Ed25519 keygen/sign/verify via openssl CLI, with wrong-signature detection tests.

Infrastructure:
- New `lists::set(list, index, value)` for in-place list mutation (takes `&list`).
- Added `rt_lists_set_i64` to C runtime (lists.c).
- Added `rt_crypto_byte_at` to C runtime (crypto.c) for raw byte access from managed strings.

### Fixed

- **Compiler (Avenys v3.12.3)**: Bitwise operators (`^ & | << >>`) were routing all ops to `MirOp::Add`;
  added proper `MirOp::Shr/Xor/BitAnd/BitOr` variants with LLVM codegen, constant
  folding, and optimizer support.
- **Compiler (Avenys v3.12.4)**: Multi-line expression continuation (binary operators at end of line).
- **lists::push**: Now returns `:list` instead of `:mu` to correctly handle realloc pointer updates.
- **SHA-256**: Uses `rt_lists_push_i64` directly for integer list operations (was routing through `rt_lists_push_ptr` causing segfaults).

### Dependencies

| Tool | Package | Purpose |
|------|---------|---------|
| `od` | coreutils (universal) | CSPRNG + binary→hex |
| `openssl` | openssl | Ed25519 keygen/sign/verify |
| `xxd` | vim-common | Ed25519 verify hex→binary |
| `/dev/urandom` | kernel | CSPRNG entropy |

### Tests (73/73 PASS)

- **bitwise_test.mire**: 6 tests (AND/OR/XOR/SHL/SHR + chained).
- **crypto_test.mire**: 19 tests — SHA-256 (5), Base64 (7), Hex (3), Ed25519 (2), CSPRNG (2).

## 2.0.0 — 2026-07-08

### Breaking: `_` → `::` naming convention

Every function name containing an underscore has been refactored to use Mire's
module path separator (`::`). This aligns all kioto APIs with the language's
namespace resolution system and eliminates inconsistent naming.

**Migration guide:** Replace `_` with `::` in the function path. For example,
`strings::from_i64(x)` becomes `strings::from::i64(x)`.

#### strings
| Old | New |
|-----|-----|
| `strings::from_i64(x)` | `strings::from::i64(x)` |
| `strings::to_i64(s)` | `strings::conv::i64(s)` |
| `strings::index_of(s, sub)` | `strings::index(s, sub)` |
| `strings::is_empty(s)` | `strings::check::empty(s)` |
| `strings::replace_first(s, o, n)` | `strings::replace::first(s, o, n)` |
| `strings::pad_left(s, w, p)` | `strings::pad::left(s, w, p)` |
| `strings::pad_right(s, w, p)` | `strings::pad::right(s, w, p)` |

#### dicts
| Old | New |
|-----|-----|
| `dicts::is_empty(d)` | `dicts::check::empty(d)` |
| `dicts::entries(d)` | `dicts::count(d)` (renamed for accuracy) |

#### fs
| Old | New |
|-----|-----|
| `fs::is_file(p)` | `fs::check::file(p)` |

#### cpu
| Old | New |
|-----|-----|
| `cpu::time_ns()` / `cpu::time_ms()` | `cpu::time::ns()` / `cpu::time::ms()` |
| `cpu::elapsed_ms(m)` / `cpu::elapsed_ns(m)` | `cpu::elapsed::ms(m)` / `cpu::elapsed::ns(m)` |
| `cpu::freq_mhz()` | `cpu::freq::mhz()` |
| `cpu::cycles_est(m)` | `cpu::cycles::est(m)` |

#### time
| Old | New |
|-----|-----|
| `time::unix_ms()` / `time::unix_ns()` | `time::unix::ms()` / `time::unix::ns()` |
| `time::elapsed_ns(s)` | `time::elapsed::ns(s)` |

#### async
| Old | New |
|-----|-----|
| `async::is_done(t)` | `async::check::done(t)` |
| `async::is_error(t)` | `async::check::error(t)` |
| `async::is_pending(t)` | `async::check::pending(t)` |
| `async::error_msg(t)` | `async::error::msg(t)` |
| `async::spawn_thread(f)` | `async::spawn::thread(f)` |
| `async::join_thread(t)` | `async::join::thread(t)` |
| `async::close_channel(c)` | `async::close::channel(c)` |

#### lists
| Old | New |
|-----|-----|
| `lists::index_of(l, v)` | `lists::index(l, v)` |
| `lists::get_str(l, i)` | `lists::get::str(l, i)` |
| `lists::is_empty(l)` | `lists::check::empty(l)` |

#### net::event
| Old | New |
|-----|-----|
| `net::event::accept_one(p)` | `net::event::accept::one(p)` |
| `net::event::has_data(f)` | `net::event::has::data(f)` |

#### net::http
| Old | New |
|-----|-----|
| `http::server_mime(p)` | `http::server::mime(p)` |
| `http::serve_file(f, p)` | `http::serve::file(f, p)` |
| `http::req_method(r)` | `http::req::method(r)` |
| `http::req_path(r)` | `http::req::path(r)` |
| `http::req_header(r, n)` | `http::req::header(r, n)` |
| `http::req_body(r)` | `http::req::body(r)` |
| `http::req_query(r)` | `http::req::query(r)` |
| `http::req_path_only(r)` | `http::req::path_only(r)` |
| `http::resp_200(b, c)` | `http::resp::success(b, c)` |
| `http::resp_404()` | `http::resp::not_found()` |
| `http::resp_302(l)` | `http::resp::redirect(l)` |

#### proc
| Old | New |
|-----|-----|
| `proc::spawn_shell(c)` | `proc::spawn::shell(c)` |

#### math
| Old | New |
|-----|-----|
| `math::min_list(l)` | `math::minlist(l)` |
| `math::max_list(l)` | `math::maxlist(l)` |
| `math::range_between(s, e)` | `math::between(s, e)` |
| `math::range_step(s, e, n)` | `math::step(s, e, n)` |

#### stats (via `math::stats`)
| Old | New |
|-----|-----|
| `stats::min_list(l)` | `stats::minlist(l)` |
| `stats::max_list(l)` | `stats::maxlist(l)` |
| `stats::range_between(s, e)` | `stats::between(s, e)` |
| `stats::range_step(s, e, n)` | `stats::step(s, e, n)` |

#### Decimal
| Old | New |
|-----|-----|
| `decimal::from_int(v)` | `decimal::int(v)` |
| `decimal::from_str(s)` | `decimal::parse(s)` |
| `decimal::to_float(d)` | `decimal::float(d)` |
| `decimal::to_str(d)` | `decimal::text(d)` |
| `decimal::div_prec(a, b, p)` | `decimal::prec(a, b, p)` |

#### Complex
| Old | New |
|-----|-----|
| `complex::from_polar(r, a)` | `complex::polar(r, a)` |
| `complex::to_str(z)` | `complex::text(z)` |

#### iter
| Old | New |
|-----|-----|
| `iter::is_empty(l)` | `iter::empty(l)` |
| `iter::index_of(l, v)` | `iter::index(l, v)` |

### Removed
- **`strings::to_string`**: Use `strings::from::i64()` instead (identical behavior).
- **`dicts::delete`**: Use `dicts::remove()` instead (identical behavior).
- **`dicts::entries`**: Use `dicts::count()` instead (returns count, not key-value pairs).

## 1.1.6 — 2026-07-07

> **Re-versioned (2026-07-03):** Old 3.x tags mapped to semver:
> - 3.11.12 → 1.0.0 (base)
> - 3.11.13 → 1.1.0 (SDL3 module)

### Changed
- **`thread::spawn` / `thread::join`**: `core/async/mod.mire` now uses the new
  namespace syntax (`thread::spawn` / `thread::join`) instead of legacy flat
  builtins (`thread_spawn` / `thread_join`). This aligns with builtin
  modularization in Avenys 3.11.44+.

## 1.1.5 — 2026-07-06

### New features

- **fs::walk**: Recursive directory traversal. Returns all file paths under a
  directory, recursively including subdirectories. Skips `.` and `..` entries.

## 1.1.4 — 2026-07-06

### Naming cleanup

- **Removed duplicate functions**: `lists::append` (alias for `push`),
  `lists::delete` (alias for `remove`), `strings::strip` (alias for `trim`).
- **Removed broken extern**: `proc::err` no longer declares non-existent
  `pal_proc_err`. Function now returns empty string with `@[deprecated]`.

### 1.1.3 — 2026-07-06

### Core cleanup

- **Removed stubs**: `gpu::available()` (hardcoded false), `lists::map/filter/fold`
  (returning dummies), `proc::on()` (empty body).
- **Namespace separators**: Fixed `basic.` → `basic::` and `strings.` → `strings::`
  in `math/complex.mire` and `core/term/mod.mire`.

### Tests

- **Extended test suite**: Tests split into modular files (`maybe.mire`, `result.mire`,
  `iter.mire`, `json.mire`, `async.mire`, `fs.mire`, `env.mire`, `proc.mire`,
  `math.mire`, `math_complex.mire`, `cli.mire`) for easier navigation.

## 1.1.2 — 2026-07-05

### Fixed

- **strings::substr:** All calls now compute length into a variable before
  passing to `substr`, avoiding a Mire runtime bug where inline
  `strings::len()` as a function argument corrupts concatenated strings.
  Fix applied across `ext/maybe`, `ext/result`, `ext/json`, `ext/ws`,
  `core/async`, `core/cli`, `core/net/http` (12+ functions affected).
- **async::channel:** Replaced undefined `proc_run("date +%s")` with
  `time::unix_ms()` — the `proc_run` function never existed in kioto's scope.
- **async::value, async::error_msg:** Fixed inline `strings::len()` bug
  in the same pattern.

### Added

- **Test suite:** 35 tests across `tests/test_smoke.mire` and
  `tests/test_ext.mire`. Run with `mire test` in the kioto directory.

## 1.1.1 — 2026-07-04

### Fixed

- **net::event:** `accept_one` bounded to 50 retries instead of infinite loop,
  returns -1 when exhausted.
- **net::http:** Removed unnecessary variable aliases in `get`, `post`,
  `build_get_request`, `build_post_request` — leftover use-after-move workarounds
  no longer needed.
- **net::http:** Fixed `if/if` patterns to `if/else` in `http_send` and `http_close`.

## 1.1.0 — 2026-07-03

### New modules

#### sdl3 — SDL3 video + rendering (`SDL_CreateWindow` + Wayland fix)
```mire
load kioto::sdl3

if sdl3::init_video() {
    set win = sdl3::create_window("My App" 640 480)
    set rend = sdl3::create_renderer(win)
    sdl3::fill_screen(rend 100 150 200)   # present first buffer → window appears
    sdl3::delay(3000)
    sdl3::destroy_renderer(rend)
    sdl3::destroy_window(win)
    sdl3::quit()
}
```
Full SDL3 FFI: `SDL_Init`, `SDL_CreateWindow`, `SDL_CreateRenderer`,
`SDL_SetRenderDrawColor`, `SDL_RenderClear`, `SDL_RenderPresent`, `SDL_Delay`.
Wrapper functions handle the Wayland requirement of committing a buffer before the
window is mapped by the compositor (Hyprland, GNOME, etc.).

### Changes

- **sdl3:** New `ext/sdl3` module with correct `:bool` return types for SDL3 C `_Bool`
  functions (`SDL_Init`, `SDL_SetRenderDrawColor`, `SDL_RenderClear`, `SDL_RenderPresent`).
- **sdl3:** Fixed `create_window` parameter type to `:str` (not `:&str`).
- **sdl3:** Window test requires renderer + `fill_screen` for Wayland buffer commit.
- **sdl2:** Fixed `create_window` parameter type from `:&str` to `:str`.
- **Compiler:** Removed debug `eprintln!` lines from `typeck.rs`.

### Design notes

- **SDL3 `:bool` vs SDL2 `:i64`:** SDL3 C API returns `_Bool` for success/failure
  functions; SDL2 returns `int` (0 = success). Module return types must match exactly
  for correct x86_64 ABI (`al` register vs full `rax`).
- **Wayland needs a buffer:** `SDL_CreateWindow` creates the surface but Wayland
  compositors only map it after the first `wl_surface.commit()` with a valid buffer
  attached. Always call `SDL_CreateRenderer` + `SDL_RenderPresent` before waiting.
- **`SDL_Delay` pumps Wayland events** but does not attach a buffer.

## 1.0.0 — 2025-06-25

### New modules

#### json — Full JSON parser, navigator, and builder (`e1a7d5a`)
```mire
set data = json::get(response, "user.name")
set age  = json::get(response, "user.age")    # "30"
set ok   = json::is_valid("{...}")
set t    = json::type_of(data, "items")       # "object" | "array" | "string" | ...
set keys = json::keys(obj, "")                # newline-separated key names
set n    = json::len("[1,2,3]", "")           # 3
set out  = json::object(pairs_vec)            # {"k":"v",...}
set out  = json::array(items_vec)             # [a,b,c]
set safe = json::quoted("hello \"world\"")    # escaped + quoted
```
Supports dot-path navigation (`user.tags.0.name`), array indexing, nested objects,
all JSON types (string, number, bool, null, object, array), and string escape/unescape.

#### maybe — Option type (`071d7d3`)
```mire
set m = maybe::some("hello")
if maybe::is_some(m) { use dasu(maybe::unwrap(m)) }
set v = maybe::unwrap_or(maybe::none(), "fallback")
set m2 = maybe::map(m, "mapped")
set m3 = maybe::and_then(m, next_maybe)
```
Tagged-string encoding (`"some:value"` / `"none"`).

#### result — Result type (`071d7d3`)
```mire
set r = result::ok("success")
set e = result::err("fail")
if result::is_ok(r) { use dasu(result::unwrap(r)) }
set v2 = result::unwrap_or(e, "default")
set em = result::unwrap_err(e)
set r2 = result::map(r, "mapped")
set r3 = result::map_err(e, "better error")
```
Tagged-string encoding (`"ok:value"` / `"err:message"`).

#### iter — Iterator utilities (`071d7d3`)
```mire
set parts = strings::split("a\nb\nc", "\n")
set n  = iter::count(parts)       # 3
set f  = iter::first(parts)       # "a"
set l  = iter::last(parts)        # "c"
set el = iter::nth(parts, 1)      # "b"
if iter::contains(parts, "b") { ... }
set idx = iter::index_of(parts, "b")
set rng = iter::range(0, 5)       # "0\n1\n2\n3\n4"
```
Operates on `vec[str]` (the standard Mire vector type).

#### ws — WebSocket client + server (`392067b`)
```mire
# Client (ws:// and wss:// with auto TLS)
set fd = ws::connect("ws://echo.example.com/")
ws::send::text(fd, "hello")
set msg = ws::recv::all(fd)
ws::close(fd)

# Server
ws::server::accept(client_fd)
set msg = ws::server::recv(client_fd, 65536)
ws::server::send_text(client_fd, "echo: " + msg)
ws::server::close(client_fd)
```
Client frames automatically masked per RFC 6455. Server frames unmasked.
Server PAL per RFC 6455 SS5.2–5.3 (handshake, frame encode/decode, XOR masking,
base64 encoding).

#### net::http server — Request parser + response builder (`757abc2`)
```mire
set method = net::http::req_method(raw)       # "GET" / "POST"
set path   = net::http::req_path(raw)         # "/api/data"
set qs     = net::http::req_query(raw)        # "a=1&b=2"
set host   = net::http::req_header(raw, "Host")
set body   = net::http::req_body(raw)         # after \r\n\r\n
set ct     = net::http::server_mime("style.css")  # MIME type
set resp   = net::http::resp_200(body, "text/html")
set notf   = net::http::resp_404()
set rd     = net::http::resp_302("/new-location")
net::http::serve_file(fd, "index.html")
```

### Changes

- **ws:** Server-side PAL functions added (`pal_ws_server_accept/send_text/recv/close`)
  with corresponding LLVM IR declarations. Client PAL rewired to use existing
  `pal_net_*` / `pal_tls_*` functions. (`418f48f` in mire)
- **ws:** Fixed `owl.toml` to export `server` submodule. (`d5cde03`)
- **maybe/result/iter:** Replaced dict-based stubs with tagged-string implementations
  that avoid LLVM codegen edge cases.
- **json:** Moved from planned `core/json` to `ext/json` to match export path.
  All helpers use `&str` borrows to avoid Mire ownership conflicts.
- **http server:** Flattened into `net::http` module to avoid 3-level module
  nesting (`kioto::net::http::server`). Functions prefixed (`server_mime`,
  `req_method`, `resp_200`, etc.) to avoid conflicts with existing client API.

### Design notes

- **Module nesting > 2 levels** requires `owl.toml` in every intermediate directory.
  When possible, flatten to 2 levels or use prefixed function names.
- **`&str` everywhere:** Mire's borrow checker is conservative — passing owned `str`
  to helper functions that consume it prevents further use of the value in the caller.
- **`str mut` building:** Long inline string concatenation can trigger codegen issues.
  Using intermediate variables or delegating to builder functions is more reliable.
- **No binary data in Mire strings:** Mire `str` is UTF-8/C-string. WebSocket frame
  construction requires C PAL functions for binary headers and XOR masking.
- **`rt_vec_get_str` spacing:** `rt_vec_get_str(v(i+1))` is parsed as function call.
  Use `rt_vec_get_str(v, i+1)` or `rt_vec_get_str(v(i+1))` (no space before `(`).

