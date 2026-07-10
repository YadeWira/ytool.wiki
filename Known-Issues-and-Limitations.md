# Known Issues and Limitations

Single consolidated list — other pages link here rather than restating these caveats
inconsistently.

## Unavailable codecs

| Codec | Status | Why |
|---|---|---|
| Oodle | 🔒 Dormant | Proprietary. Loader is open and ready (`-oodle<path>`, the `-oodl#` multi-library attempt); activates only if *you* supply your own `oo2core`/`oo2ext` library. No open-source encoder exists that reliably round-trips arbitrary real-world Oodle streams, so a self-contained open build is not possible. |
| TAK | ❌ Impossible | No open-source **encoder** exists anywhere, only a reverse-engineered decoder (FFmpeg). `decode(precomp(x))==x` requires re-encoding to verify — with nothing to re-encode with, there's no path forward at all, not even a dormant/loader-ready one. |
| `jojpeg` | ❌ Unavailable | No known public source for the library this codec would load. Unlike Oodle, there's no confirmed legal path for a user to supply one either. |

See [Codec Reference](Codec-Reference#closed--unavailable-codecs) for detail.

## gdeflate removed

`gdeflate` (DirectStorage/GPU-decompression codec, `PrecompDStorage.pas`) has been
removed from the codebase entirely (no longer in `ytool.dpr`, no longer registered in
`PrecompMain.pas`, no longer listed by `precomp --help`). It was **dead code in every
FPC build, including Windows**: the unit's real implementation was gated behind
`{$IF DEFINED(MSWINDOWS) AND NOT DEFINED(FPC)}`, which is never true under FPC on any
platform — every FPC build silently got the empty `{$ELSE}` no-op stub. Since
DirectStorage/GDeflate is DirectX-specific with no cross-platform meaning, removing it
outright was preferred over trying to give it a real FPC implementation.

## External-process execution: fixed on Linux (except one loader gap)

Two independent features shell out to an external program: the `-e<exe>`
external-codec mechanism (`precompressor/PrecompEXE.pas`) and the legacy `execute`
command (`io/IOExecute.pas`, see [Legacy Toolkit](Legacy-Toolkit#execute)). Both now
work on Linux, built on FPC's `TProcess` (fork/exec + pipes), mirroring the
pipe/thread architecture the Windows `CreateProcess` code already used:

- `common/Utils.pas` — `Exec`/`ExecStdin`/`ExecStdout`/`ExecStdio` implemented for
  Linux.
- `precompressor/PrecompUtils.pas` — `PrecompExec*` implemented for Linux.
- `precompressor/PrecompEXE.pas` — `ExecStdioProcess` (the `-e<exe>` STDIO mode,
  including the persistent `<library>`/`[library]` process variant) implemented for
  Linux.

Verified end-to-end with real external processes (`cat`, `cp`, small shell scripts)
across all four `execute` I/O modes (file/stdin/stdout/stdio), including a
multi-chunk large file. This also surfaced and fixed two real bugs that predate the
Linux port and would affect Windows too, never having been exercised with a real
process before:
- `@Output` (address of a procedural-type variable) returned the *routine itself*,
  not its address, without the `@@` form — the background reader thread
  dereferenced garbage and crashed. Fixed in all Windows and Linux call sites.
- `io/IOExecute.pas`'s `Callback` used a `threadvar` that `ExecStdio`'s internal
  background reader thread (a different OS thread) never saw, plus `InFile`/`OutFile`
  defaulted to `''` instead of `data.in`/`data.out`. Replaced the threadvar with an
  array indexed by worker id (same pattern `_ExecOutput`'s `Instance` already used).

**Remaining gap**: `precompressor/PrecompDLL.pas`'s legacy DLL-plugin auto-discovery
(scans the plugins folder for any `.dll` exporting `PrecompInit`+`PrecompCodec` via PE
export-table parsing) only globs `*.dll` and only understands the PE format — an
already-compiled `.so` wouldn't be found, and finding it would need a from-scratch ELF
`.dynsym` parser. This is a separate, narrower mechanism from the two above (a
convenience auto-loader, not the primary codec-loading path used by
packpng/wavpack/etc.), with no existing plugin in this repo to test against. Left as a
permanent limitation pending real demand.

## Legacy toolkit reliability

| Command | Status |
|---|---|
| `find` → `extract` | ✅ Verified bit-exact end-to-end |
| `erase` | ✅ Verified: zeroes exactly the matched byte ranges in-place, rest of the file untouched, size unchanged |
| `generate` | ✅ Consumer identified: `precompressor/PrecompSearch.pas` loads its `YTOOL_DB`-tagged output as a `.xtl` plugin to force a known codec for previously-seen streams |
| `replace` | ⚠️ **Inconsistent exit codes** (`0` vs `2`, no error message) across identical repeated runs — narrowed to a silent worker-error swallow in `common/Threading.pas` (now instrumented with logging, not fixed) |
| `execute` | ✅ Verified on Linux with real external tools across all 4 I/O modes (see above); Windows verification still limited to confirming it dispatches |

Full detail: [Legacy Toolkit](Legacy-Toolkit).

## `-mflac`: one-directional 32-bit/64-bit cross-architecture incompatibility

A `.pmp` whose FLAC stream was encoded by the **64-bit** Windows build fails to
decode with the **32-bit** build (`Exception: Error in the method 'flac'`).
Confirmed NOT an issue in any other direction or combination:

| Encoded by | Decoded by | Result |
|---|---|---|
| 32-bit | 32-bit | ✅ bit-exact |
| 64-bit | 64-bit | ✅ bit-exact |
| 32-bit | 64-bit | ✅ bit-exact |
| 64-bit | 32-bit | ❌ fails |

Investigated and ruled out as the cause: libFLAC's legacy hand-written i386 asm
routines (`WITH_ASM=OFF` made no difference), and floating-point precision
differences between i386's default x87 path and x86-64's SSE2 (forcing
`-mfpmath=sse -msse2` on the 32-bit build made no difference either). Root
cause not identified. Every other codec (zlib, lz4, zstd, LZMA, packpng,
lzo1x, packjpg, brunsli, packmp3, wavpack, preflate) has been verified
bit-exact in the 64-bit-encode/32-bit-decode direction specifically — this is
FLAC-only. Practical impact: encoding and decoding entirely on one
architecture always works; only mixing a 64-bit encode with a 32-bit decode
is affected, an unusual scenario for real usage. See
[Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)
for what was tried.

## Fixed since this page was first written

`LICENSE` previously said `Copyright (c) 2016-2022 Razor12911` while the MIT header in
`ytool.dpr` said `2016-2023` — both now read `2016-2023`.

## No CI

There is no automated CI running `tests/regression.sh` on this repo — see
[Contributing](Contributing). Every verification claim in this wiki (codec round-trips,
the [Testing & Regression Suite](Testing-and-Regression-Suite) pass counts) was run
manually, not by a bot on every commit.

## No performance/benchmark data

No compression-ratio or speed benchmarks have been published for `ytool` — none exist
to publish yet. Not claimed anywhere in this wiki; if you run your own, consider
opening an issue with the numbers.
