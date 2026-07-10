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

## `-mflac` on 32-bit Windows: the encoder silently never runs (not just a cross-arch decode bug)

Originally logged as a narrower "64-bit-encoded streams fail to decode on the
32-bit build" issue. Further investigation found the real, bigger problem:
**on the 32-bit build, `FlacEncode` (`precompressor/PrecompMedia.pas`) fails
internally and returns 0 every time** — `MediaProcess`'s
`if (Res > 0) and (Res + Y < StreamInfo^.NewSize)` check
(`PrecompMedia.pas:1036`) then correctly declines the codec and falls back to
storing the stream literally, same graceful-degradation path used whenever a
codec can't improve on the original. That fallback is *why* `-mflac` never
showed up as failing in same-architecture testing: encoding on 32-bit produces
no real FLAC data at all (confirmed directly — a 160,044-byte WAV comes out
as a 160,114-byte "encoded" stream, 70 bytes of container overhead over the
original, vs. 146,997 bytes — a genuine ~8% reduction — from the 64-bit
encoder on the *same* input and compression level), so "32-bit encode → 32-bit
decode" round-trips by reconstructing literal bytes, never really exercising
FLAC at all. Decoding only ever breaks when it's actually asked to decode a
*real* FLAC stream — which on 32-bit only ever happens if that stream came
from the 64-bit encoder:

| Encoded by | Decoded by | Result | Why |
|---|---|---|---|
| 32-bit | 32-bit | ✅ bit-exact | Fallback round-trips literal bytes; no real FLAC data on either side |
| 64-bit | 64-bit | ✅ bit-exact | Real FLAC encode/decode, both work correctly on 64-bit |
| 32-bit | 64-bit | ✅ bit-exact | Fallback's literal bytes decode trivially regardless of which build decodes them |
| 64-bit | 32-bit | ❌ fails | The *only* case that ever hands the 32-bit build a genuine FLAC stream to decode |

Not yet isolated further: `FlacEncode` returns 0 via one of two paths in the
same function — either `FLAC__stream_encoder_init_stream` fails outright (the
whole encode loop is skipped), or `FLAC__stream_encoder_process_interleaved`
fails partway through (most likely libFLAC's own internal encoder self-check,
enabled via `FLAC__stream_encoder_set_verify(ctx, True)`, which decodes what
it just encoded and compares against the source — a mismatch there would mean
the 32-bit build's FLAC *decoder* can't even correctly decode its *own*
encoder's output, a deeper bug than just cross-build incompatibility).
Distinguishing these needs instrumentation + a rebuild, not done yet.

Investigated and ruled out as unrelated: libFLAC's legacy hand-written i386
asm routines (`WITH_ASM=OFF` made no difference), floating-point precision
differences between i386's default x87 path and x86-64's SSE2 (forcing
`-mfpmath=sse -msse2` on the 32-bit build made no difference), and LPC
analysis complexity (compression level 0, which skips LPC entirely in favor
of simple fixed predictors, still produces the same near-literal-size output
on 32-bit — ruling out anything level/analysis-dependent).

Every other codec (zlib, lz4, zstd, LZMA, packpng, lzo1x, packjpg, brunsli,
packmp3, wavpack, preflate) has been verified to genuinely compress AND
round-trip bit-exact in the 64-bit-encode/32-bit-decode direction — this is
FLAC-only. Practical impact: `-mflac` currently provides no real compression
benefit on the 32-bit build (silently falls back to literal storage every
time), though it remains harmless/reversible since the fallback is always
taken. See [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)
for what was tried.

## `-mzlib -dd1` (external dedup via srep): cross-architecture failures, newly found

While re-verifying the above with `tests/regression-windows.ps1`'s new
cross-architecture mode (64-bit encode, 32-bit decode) across the full
corpus, `-dd1` (external dedup, shells out to `srep.exe`/`srep-x86.exe`)
failed on 8 of 12 corpus files — every file with actual dedupable content;
it passes on empty/tiny/purely-random inputs where srep has nothing real to
do.

Investigated via code review (no VM available for this pass — see
`precompressor/PrecompMain.pas:2481-2497` for encode's srep invocation,
`:2986-2993` for decode's, both against the `contrib/.csrc/srep` clone,
Intensity/srep). ytool uses `-m1` (content-defined chunking,
`SREP_METHOD1`); the compressed stream is fully self-describing (a header
plus fixed-width `STAT`(uint32)/`Offset`(uint64) arrays via
`ENCODE_LZ_MATCH`/`DECODE_LZ_MATCH`, `srep.cpp:108-131`) — decode never
recomputes hashes/chunk boundaries or reads any encode-time CLI flag back.
Ruled out as the cause:

- **LZ dictionary auto-sizing from physical memory** — real and
  architecture-dependent (`_32_only(vm_mem=1536*mb)`, `srep.cpp:235`), but
  it's a `-m0`-only, compress-time-only parameter never read during decode.
- **A `NUMBER` typedef** (`size_t` on 64-bit, plain `int` on 32-bit,
  `srep.cpp:61,65`) — confined entirely to in-memory loop-index variables in
  `hashes.cpp`/`compress.cpp` (the greedy hash-chain matcher, `-m4`/`-m5`
  only); never appears in `compress_cdc.cpp` (the actual `-m1` path) or
  anywhere serialized to the wire format.
- **Raw struct/pointer writes bypassing the `STAT`-array format** — checked
  every disk write in `srep.cpp`; all are `sizeof(STAT)*N`-based. The one
  struct holding raw pointers (`COMPRESSED_BLOCK`, `srep.cpp:164-171`) is an
  in-memory linked-list node, never `fwrite`n directly, and belongs to the
  `FUTURE_LZ`/`INDEX_LZ` modes ytool doesn't use anyway.
- **File offset/position handling** — uniformly `_fseeki64`/`fseeko64` and a
  fixed `uint64 Offset` type throughout; no 32-bit truncation found.
- **The Windows threading shim** (`contrib/srep-win32/ThreadsWin32.c`,
  written this session) — each worker gets its own copy of the rolling-hash
  state, and task completion order is enforced by a real per-task `Event`
  wait, not first-finisher-wins; no reordering race found.

One genuine architecture-dependent divergence WAS found but doesn't fit the
symptom: `compress_cdc.cpp:130,137` picks its CDC chunk-boundary rolling hash
type as `PolynomialRollingHash<size_t>` on the SSE4.2-less fallback path
(`hashes.cpp:225`), making the boundary-decision modulus 2^32 on i386 vs 2^64
on x86_64 — genuinely architecture-dependent, but it only affects
*compress-side* chunk placement (self-describing, decode just replays
whatever the encoder chose), so it can't by itself explain a *decode*-side
corruption.

**Not yet checked** (needs the VM, paused while another instance is using
it): whether the two `srep.exe`/`srep-x86.exe` binaries actually trace to
bit-identical source+flags beyond the one intentional 32-bit-only patch (an
inline-asm CRC32 register-constraint fix in `Compression/SREP/hashes.cpp`,
`"rm"`→`"qm"`, see [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows))
— confirmed via `git log` that both were built from the same clone/commit
(`48f4b97a`), but haven't yet confirmed the *currently-deployed* win64
`srep.exe` binary on the VM was actually rebuilt from that same state (vs.
being an older binary predating the patch). Next step once the VM is free:
diff the two binaries' behavior directly (e.g. compress the same file with
each standalone, outside ytool, and compare), rather than more source
reading — every source-level hypothesis checked so far has come up clean.

## Fixed since this page was first written

`LICENSE` previously said `Copyright (c) 2016-2022 Razor12911` while the MIT header in
`ytool.dpr` said `2016-2023` — both now read `2016-2023`.

## CI: Linux + Windows core smoke-test, not full plugin coverage

`.github/workflows/ci.yml` runs `tests/regression.sh` on every push/PR, on both
`ubuntu-latest` and `windows-latest`. Windows CI builds `ytool.exe` with FPC only
(via Lazarus, `choco install lazarus`) — no mingw-w64 cross-compiled plugin DLLs,
so codecs that need one (packjpg, brunsli, packmp3, WavPack, FLAC, preflate,
fast-lzma2, lzo2, packpng) run over 0 streams in that job (trivially reversible,
same graceful-degradation `regression.sh` already accepts when an optional tool
is missing locally) — real coverage of those needs the manual Windows-VM flow
(`contrib/build-plugins-windows.sh` + `tests/regression-windows.ps1`). Every
verification claim elsewhere in this wiki (codec round-trips, the
[Testing & Regression Suite](Testing-and-Regression-Suite) pass counts) beyond
what CI covers was run manually, not by a bot on every commit.

## No performance/benchmark data

No compression-ratio or speed benchmarks have been published for `ytool` — none exist
to publish yet. Not claimed anywhere in this wiki; if you run your own, consider
opening an issue with the numbers.
