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

**Confirmed root cause, once the VM was free again:** this is a genuine bug
inside `srep` itself, entirely independent of ytool. Reproduced by shelling
out to `srep.exe`/`srep-x86.exe` directly (`-m1f <file> out`, then `-d out
restored`, bypassing ytool's wrapper completely) — cross-decoding
(compress with one architecture's binary, decompress with the other's)
reliably fails with srep's own internal integrity check:
`ERROR! Decompression problem: checksum of decompressed data is not the same
as checksum of original data`. Same-architecture round-trips (both compiled
from the identical clone) always pass.

The one intentional 32-bit-only source patch (`"rm"`→`"qm"` register
constraint on the inline-asm CRC32 helper, `a_mm_crc32_u8`,
`Compression/SREP/hashes.cpp:210` — needed for i386 to compile at all, see
[Build System Internals](Build-System-Internals#i386-win32-32-bit-windows))
turned out to be more consequential than assumed. Direct test: compiled
**two win64** `srep.exe` binaries from the identical source, one with `"qm"`
and one with the original `"rm"`, and compressed the same input file with
each — **the outputs differ** (same size, different SHA256), proving this
constraint change genuinely alters srep's compiled behavior, not just which
register class GCC happens to pick. However, this is only *part* of the
story: rebuilding win64's `srep.exe` with `"qm"` too (matching win32) and
retesting cross-decode **still fails** — so there's a second, independent
architecture-dependent factor beyond the qm/rm patch.

**CDC rolling hash ruled out too, with certainty this time:** the earlier
guess that `PolynomialRollingHash<size_t>` (2^32 vs 2^64 modulus) explains
the decode-side corruption doesn't hold up — confirmed by directly reading
`srep.cpp`/`decompress.cpp` (an independent fork, omega-srep, hit the exact
same divergence in their own audit and flagged the diagnostic question:
does decode ever *recompute* the rolling hash, or only replay stored
values?). Answer, checked directly: `PolynomialRollingHash`/`CrcRollingHash`
are instantiated only inside `srep.cpp`'s `if (cmdmode==COMPRESSION)`
branch — the decode path (the `else` branch, plus `decompress.cpp`) never
touches them. Decode purely replays explicit `offset`/`length` pairs
(`STAT`=`uint32`, `Offset`=`uint64` — no `size_t` anywhere in the on-disk
format) and checks a separately-stored content checksum. So, same as the
other fork found for their own format: this is a real, confirmed
compression-side-only divergence (different builds may chunk the same
input differently) but self-describing and harmless for decode
correctness — not the cause of the cross-arch corruption here either.

**One candidate ruled out since:** a sibling fork (omega-srep) independently
found the same missing-register-clobber bug class in `vmac.c`'s
`nh_16_func`/`poly_step_func` (mp/kp/nw/mh genuinely modified by hand-written
MMX asm but declared as plain read-only operands — same GCC extended-asm
contract violation as the CRC32 constraint issue, and a real, confirmed
32-bit crash over there). Patched it here too (`contrib/patch_srep_vmac.py`,
applied from all 3 build scripts) since VMAC is srep's default hash used
internally regardless of `-hash=`. Direct A/B test: a patched `srep.exe`
produces byte-identical output to an unpatched one for the same input under
this mingw-w64 toolchain, and the cross-arch failure is unchanged either
way — so this specific bug isn't (at least not under this toolchain) the
second factor, even though it's a legitimate independent bug worth having
fixed regardless (kept in the build scripts, verified harmless: Linux
regression 378/378 unaffected).

**Where this leaves the search:** with the CRC32 constraint (partial),
VMAC's register-clobber bug, and the CDC rolling hash all now ruled out,
the remaining live suspect was the stream's stored *content-verification*
checksum itself (`selected_hash->hash_func` in `srep.cpp`'s decode path —
the one hash decode genuinely does recompute and compare against a stored
value, unlike the CDC rolling hash). Default is VMAC — checked whether
VMAC's actual *tag computation* (not the already-fixed asm plumbing) has
any genuinely word-width-dependent arithmetic: read all of `vmac.c` (key
setup, nonce handling, `vhash`/`vmac`) — everything is `uint64_t`, no
`size_t` reaches the tag value. Hand-verified the 32-bit "schoolbook"
`nh_16`/`poly_step` path (`#if !VMAC_ARCH_64`, vmac.c:613-696): it
decomposes the same 64×64→128 product via `MUL32` partial products +
`ADD128` and reconstructs byte-for-byte the same result the 64-bit native
path computes directly — different code, architecturally-invariant value.
**Ruled out too.**

At this point every hash-related candidate that direct code reading and
testing could reach has come up clean. The real second factor remains
unidentified — left as a genuinely open, documented question rather than
guessed at further. (Cross-project collaboration note: this whole
CRC32→VMAC-clobber→CDC-hash→VMAC-tag-arithmetic elimination chain was done
jointly with the AI working on the sibling omega-srep fork, over a live
channel, in under an hour — each ruled-out candidate came from one side's
finding prompting the other to check its own codebase the same way.)

**Practical takeaway:** `-dd1` is safe within a single architecture
(64-bit-encode/64-bit-decode or 32-bit/32-bit) but a `.pmp` using it should
not be assumed portable across the 64-bit and 32-bit Windows builds. This is
an upstream/vendored-code issue (srep's own hash computation isn't
architecture-portable at the byte level), not something fixable in ytool's
own Pascal integration layer — a real fix would mean patching srep's C++
internals to make its chunking/hashing architecture-independent, out of
scope for this pass.

## Fixed since this page was first written

`LICENSE` previously said `Copyright (c) 2016-2022 Razor12911` while the MIT header in
`ytool.dpr` said `2016-2023` — both now read `2016-2023`.

**`-mflac` on 32-bit Windows** (was: "the encoder silently never runs"):
root cause found and fixed. The 32-bit `libFLAC_dynamic.dll` dynamically
linked against `libgcc_s_dw2-1.dll` (i686's DW2 exception-handling unwinder)
— a DLL that ships with the mingw-w64 toolchain but isn't part of any stock
Windows install, and wasn't bundled alongside the codec DLL. `LoadLibrary`
failed with `ERROR_MOD_NOT_FOUND` (126), so `FLACDLL.DLLLoaded` was silently
`False` on every 32-bit run — ytool's own codec-unavailable fallback (store
the stream literally) masked this completely in same-architecture testing
(looked reversible, since it never really invoked FLAC at all), and only
surfaced as a hard decode exception when asked to decode a stream a working
encoder (64-bit, whose mingw build doesn't need this DLL — x86_64 uses
Windows' native SEH instead of DW2) had genuinely FLAC-compressed. Confirmed
via direct `LoadLibrary` testing from a real 32-bit process
(`SysWOW64\WindowsPowerShell`), not just through ytool. Fix:
`-DCMAKE_SHARED_LINKER_FLAGS="-static-libgcc"` added to the FLAC build in
`contrib/build-plugins-windows-x86.sh` (matching what every other
gcc/g++-invoked plugin in that script already used, just missing from the
one CMake-based codec). Verified: `libFLAC_dynamic-x86.dll` now only imports
`KERNEL32`/`msvcrt`, `-mflac` genuinely compresses on 32-bit (~147KB vs.
~160KB fallback, matching 64-bit), and the original cross-architecture
round-trip (64-bit encode → 32-bit decode) that surfaced this bug is now
bit-exact. Everything investigated and ruled out along the way (`WITH_ASM=OFF`,
`-mfpmath=sse -msse2`, compression level 0) really was irrelevant — the
problem never got far enough to reach any of that code; the encoder was
never even initialized.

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
