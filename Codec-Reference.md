# Codec Reference

This page goes deeper than the README's status table: per-codec library source, the
exact `-m` name(s), binary form per platform, and how "verified" was actually
established for each. See [CLI Reference](CLI-Reference#full-static--m-codecmethod-name-list)
for the complete flat name list.

**Verification methodology**, stated once here rather than repeated per codec below:
every codec's own `Process` step performs a `CompareMem`/hash round-trip check before
returning success — that's the reversibility contract itself (see
[Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract)), true for
every codec regardless of platform. Beyond that self-check, each codec listed as
"✅ verified" below was additionally exercised through `precomp`+`decode` end-to-end on
real or synthetic sample data on the platform(s) marked, with the final decoded output
byte-compared against the original — not just "compiles" or "the internal self-check
passed once."

## zlib / deflate / preflate / png

- **`-m` names**: `zlib`, `reflate`, `preflate`, `png`
- **`reflate` cannot work in this build.** It needs `RAW2HIF_DLL.DLL` and
  `HIF2RAW_DLL.DLL`, which nothing in this repo builds and which have no known public
  source. Without them the codec is disabled and `Scan1` returns without looking: it
  reports `0 / 0` on the same deflate streams where `zlib` and `preflate` report
  `6 / 6`. Same category as `jojpeg` and Oodle's codec. (xtool 0.9.9 ships both DLLs;
  they are not redistributable here.)
- **Library**: zlib (system, always available); [deus-libri/preflate](https://github.com/deus-libri/preflate)
  improves reconstruction of raw-deflate streams from *any* encoder's settings, not
  just zlib's own.
- **PNG** isn't a separate compression library — it's zlib/preflate applied to a PNG
  file's `IDAT` chunk stream specifically.
- **Linux**: `libz.so.1` (system) + `libpreflate.so` (plugin build). **Windows**: zlib
  built into the binary + `preflate_dll.dll`.
- Verified ✅ Linux, ✅ Windows.

## PNG family (alternative) — packPNG (`packpng`)

- **Library**: [packPNG](https://github.com/YadeWira/packPNG) (same author as `ytool`,
  sibling project) — preflate + WebP-lossless (`TCIP` backend), a real 2-D image codec
  applied to the un-filtered pixels, not just deflate re-encoding of the raw `IDAT`
  bytes the way the classic `-mpng` above does.
- **Linux**: `libpackpng.so`. **Windows**: `packpng.dll`.
- Covers PNG, APNG, JNG, and MNG — detected by walking `[length+type+data+crc]`
  chunks with CRC32 validation to find the exact size of an embedded container inside
  a larger arbitrary file. PNG/APNG/JNG terminate at `IEND`; MNG terminates at `MEND`
  instead — MNG's own embedded PNG/JNG sub-images *do* each end in their own `IEND`,
  but since MNG's chunk layout is flat (no real nesting), the walker just ignores
  `IEND` entirely in MNG mode and only stops at the container's true `MEND`.
- **Ratio**: ~45.7% on real-world PNGs vs. the classic `-mpng`'s ~100% (i.e. almost no
  gain) on the same corpus — the classic codec only re-encodes the already-optimally
  -compressed deflate stream, while `packpng` models the actual pixels. MNG/JNG/APNG
  gains vary by content (real-world MNG sample set: ~67-92% of original).
- Verified ✅ Linux — 16/16 real-world PNGs (packPNG's own benchmark set), 10/10
  real-world MNG, 13/13 real-world JNG, and 2/2 real-world APNG (animated) from a local
  file-format sample collection, all bit-exact. ✅ Windows (VM round-trip on a real
  PNG, bit-exact).

## LZ4 (`lz4`, `lz4hc`, `lz4f`)

- **Library**: liblz4, **loaded dynamically** by `imports/LZ4DLL.pas` — `liblz4.dll` on
  Windows, `liblz4.so` shipped next to the binary on Linux, falling back to the system
  `liblz4.so.1` only as a last resort. (An earlier version of this page said liblz4 was
  built into the binary. There *is* a native lz4 object linked in, but it serves only the
  internal prefetch cache; no codec reconstructs streams through it.) **1.11.1** since
  0.9.9a (before: commit `0774d05`, 1.10.0 + a read-out-of-bounds fix). 1.11.1 differs
  from 1.10 in fast mode, HC levels 1, 2 and 10–12: `.lz4` files written by lz4 1.10 at
  `-1` (CLI default) or `-12` are now stored literally, files from 1.11.1 reproduce at
  every level tried, `-3`..`-9` reproduce from either. Same `.pmp` bytes on Linux and
  real Windows 10 x64/x86.
- **Version matters for correctness.** Between lz4 1.9.4 and 1.10.0 `LZ4HC_CLEVEL_MIN`
  moved from 3 to 2, so level 2 is a different algorithm in each. Measured end to end:
  encode against one version, restore against the other, and the stream either fails or
  comes back the same length with different bytes. Linux used the distro's copy until
  `liblz4.so` was shipped for this reason.
- **`-mlz4f` (framed)** ✅ Linux, ✅ Windows — after two fixes. The destination bound was
  computed without the frame preferences, 4 bytes short whenever a content checksum was
  present, which rejected every 64 KB-block frame; and the level search seeded 2..12,
  which under 1.10.0 no longer covers the level-1 fast path the CLI uses by default.
  Known limit on **32-bit**: fast-mode frames reproduce only with 64 KB independent
  blocks, because lz4 picks its fast-path hash by word size (`lz4.c`,
  `sizeof(reg_t)==8`). Stored literally otherwise, still bit-exact.
- **`-mlz4` / `-mlz4hc` (raw blocks)** ⚠️ report `0 / 0` — not even detection — on raw
  blocks produced by the lz4 library, at every size tried, in both modes, with the size
  limit raised and a first token byte inside the `$F0..$F4` range the heuristic keys on.
  The detection path swallows exceptions from its pure-Pascal probe with an empty
  `except`, which would produce exactly this. Not yet diagnosed.
- **`-lz4<path>` is repeatable** (xtool 0.9.9): each occurrence is a candidate, tried in
  order until one loads.

## Zstandard (`zstd`)

- **Library**: libzstd **1.6.0**, **loaded dynamically** by `imports/ZSTDDLL.pas` — not
  linked in, as an earlier version of this page said. Verified with `strace`. The zstd
  objects compiled into the binary are not what `-mzstd` uses.
- **Shipped since 2026-11-25** (`libzstd.so` / `libzstd.dll`, built by the
  `build-plugins-*` scripts from their own checkout, `contrib/.csrc/zstd-lib`). Before,
  no package carried it: Linux loaded the distro's `libzstd.so.1`, and on Windows
  `-mzstd` stored every stream literally (measured on the v0.9.8 x64 zip: `.pmp` = input
  + 50 bytes). Why 1.6.0: its output equals 1.5.7's in 264 of 264 cases measured (4
  inputs × levels 1–22 × checksum on/off, `ZSTD_compress2` and `ZSTD_compressCCtx`),
  while 1.5.2 differs in 189. So `.pmp` files made against a distro 1.5.7 still restore,
  and frames from a current `zstd` reproduce; frames written by 1.5.2 do not (they never
  did on a 1.5.7 system either). Checked on Linux and real Windows 10 x64 and x86: the
  same `.pmp` bytes on all three, each decoding the others'.
- **Was dead until recently, under a ✅.** `Scan1` found the frame magic and decompressed,
  then filled `Option` with the codec's own defaults and never read the frame header. The
  re-encode ran with the library's defaults, including `ZSTD_c_checksumFlag = 0`, while
  the `zstd` CLI writes a checksum by default — so every CLI-written frame failed
  `CompareMem` and was stored literally. It was not a version skew: a frame written by
  the exact libzstd this project links failed the same way. Nothing had tested it; the
  suite never named `-mzstd`. Fixed by recording the frame descriptor (checksum and
  content-size flags) and applying it in both `Process` and `Restore`.
- **Residual, safe, documented in `PrecompZSTD.pas`:** frames written from a pipe carry no
  content-size field and still store literally; and at levels 5–15 the CLI's chunked
  streaming and this codec's one-shot call produce different bitstreams for inputs above
  about 530 KB. `-mzstd:b128` selects a streaming path that reproduces the CLI exactly —
  measured against libzstd 1.5.7 with a positive control. **Do not "fix" the residual by
  making streaming the default**: tried and refuted by three independent checks, because
  it breaks one-shot frames, which is how applications calling `ZSTD_compress()` on a
  buffer write zstd — the common case in game archives.
- **`-zstd<path>` is repeatable** (xtool 0.9.9).

## LZO (`lzo1x`, `lzo2a`, `lzo1c`)

- **Library**: [Oberhumer LZO](https://www.oberhumer.com/opensource/lzo/) 2.10.
- **Linux**: system `liblzo2.so.2`. **Windows**: `lzo2.dll` (cross-compiled from the
  official tarball).
- A regression fixed this session: `LZORestore`'s `lzo1c` branch had a copy-paste bug
  calling `lzo2a_999_compress` instead of `lzo1c_999_compress` (the two produce
  different bitstreams, so decode could never round-trip an `lzo1c` stream correctly).
  Fixed and verified against the real library.
- **Reproduces only the `lzo1x_999` family.** Both `LZOProcess` and `LZORestore` call
  `lzo1x_999_compress_level` and nothing else, iterating its levels 1..9; `lzo1x_1` is a
  different algorithm, not a level of it, and is unreachable by construction. Measured:
  999 data reports `1/1`, `lzo1x_1` data reports `0/1` and is stored literally.
- **Round-trip coverage existed; an engagement assertion did not.** `regression.sh`
  compiles `tests/lzo_gen.c` on the fly and generates `50_lzo1x.bin`, on which `-mlzo1x`
  genuinely engages (32 512 → 200 089 bytes). But nothing *required* it to: there was no
  `CODEC_EXPECT` entry, so a dead lzo codec would still have passed. That entry now
  exists, on `50_lzo1x.bin`.
- Verified ✅ Linux, ✅ Windows — for the 999 family.

## JPEG — packJPG (`packjpg`)

- **Library**: [packJPG](https://github.com/YadeWira/packJPG) — the `ytool` author's
  own fork (pinned to tag `v5.0f`), **not** the original [packjpg.encode.su](http://packjpg.encode.su)
  release; built from that fork by `contrib/build-plugins-linux.sh`/`-windows.sh`.
  Licensed LGPL v3 in the fork —
  see [Licensing and Third-Party Attribution](Licensing-and-Third-Party-Attribution#copyleft-components)
  for why that's fine (loaded as a separate runtime library, not statically linked).
  `v4.0f` added native support for arithmetic-coded JPEGs (SOF `0xC9`/`0xCA`,
  the QM-coder variant per T.81 Annex D/F/G) alongside the existing Huffman
  path — purely additive (same `format_version_current`, Huffman `.pjg` output
  unchanged) — verified with a real arithmetic-coded JPEG (`cjpeg -arithmetic`):
  round-trips bit-exact and genuinely compresses (97.1% vs. no gain before
  `v4.0f`, since brunsli doesn't cover this JPEG variant either).
- **Linux**: `libpackjpg.so`. **Windows**: `packjpg_dll.dll`.
- **Gotcha**: FPC unmasks FPU exceptions by default; packJPG's DCT math assumes the
  IEEE-masked mode C programs normally get, so without a fix it SIGFPEs and crashes.
  Fixed via `SetExceptionMask(...)` right after the library loads
  (`imports/PackJPGDLL.pas`) — see [Codec Plugin System](Codec-Plugin-System).
- **`v5.0f` was a security bump**, not a feature one: `v5.0d` hung on 30 of 180 corrupt
  inputs in `decode_ari` (an unbounded escape chain), `v5.0f` on none. A `.pmp` is
  untrusted input at decode time, so that path is reachable.
- **Windows thread model.** The DLL is built with MinGW's **win32** thread model on
  purpose, and that choice has a known cost: packJPG's own documentation reports that a
  win32-model DLL faults with `0xC0000005` (`EAccessViolation`) at process **exit**, after
  the conversion has already succeeded — which matches what `ytool` sees on Windows decode
  (exit 0, bit-exact output, the fault at teardown). The **posix** model removes that fault
  and instead deadlocks 6 of 6 times on Windows 10 19044 when the DLL is loaded into a
  process whose threads already exist. `ytool` loads it at unit initialization, before its
  own worker pool — and still deadlocked under posix, so loading early is not sufficient
  for an FPC host; whether the FPC runtime had threads of its own at that instant was never
  measured. Between a cosmetic fault that corrupts nothing and a silent hang, this build
  stays on win32. (Also: building posix **statically** is not an untried alternative — it
  is functionally packJPG's own published DLL, the one the deadlock was measured against.)
- xtool 0.9.9 removed packJPG entirely. It stays here; the "pack" projects are due for a
  rework and this entry will change with them.
- Verified ✅ Linux, ✅ Windows.

## JPEG (alternative) — brunsli (`brunsli`)

- **Library**: [google/brunsli](https://github.com/google/brunsli) (+ brotli, vendored
  as a build dependency).
- **Linux**: `libbrunsli.so`. **Windows**: `brunsli.dll` (cmake+mingw-w64, linking only
  the library targets — the upstream test suite uses gtest and can't run cross-host,
  so it's excluded from the build entirely, not just skipped).
- Verified ✅ Linux, ✅ Windows.

## MP3 (`packmp3`)

- **Library**: [YadeWira/packMP3](https://github.com/YadeWira/packMP3) v2.0a — a
  successor fork of the original `packjpg/packMP3` v1.0g (same author as packJPG/
  packPNG). Adds full MP3 family support (was MPEG-1 Layer III only — now MPEG-1/2/
  2.5, all channel modes, CBR/VBR), intra-file (`-k`) and batch (`-th`) threading,
  retuned entropy models. Same 4 source files and `pmplib_*` function set the
  Pascal binding already expects — no API changes.
- **BREAKING**: the retuned entropy models mean the compressed bitstream itself is
  not compatible across major versions (upstream's own release notes say so
  explicitly) — any `.pmp` made with `-mpackmp3` before this migration can no
  longer be decoded. Accepted given ytool is pre-1.0 (same call as the
  [omega-srep migration](Known-Issues-and-Limitations)).
- **Linux**: `libpackmp3.so`. **Windows**: `packmp3_dll.dll`.
- **Gotcha**: same FPU-exception-masking fix as packJPG (`imports/PackMP3DLL.pas`).
  Also: on Windows, the actual `pmplib_*` function bodies are compiled out entirely
  unless `-DBUILD_LIB` is passed (they live inside `#if defined(BUILD_LIB)` in the
  `.cpp`, not just the header) — an easy silent-failure trap if you're compiling by
  hand instead of using `build-plugins-windows.sh`.
- **v2.0 vs v2.0a**: the initial `v2.0` tag failed to build (`std::atomic`/
  `std::thread` used without `#include <atomic>`/`<thread>` anywhere in the tree —
  a real upstream bug, reproduced with both clang++ and g++14). Already fixed on
  their `master`; `v2.0a` is that fix, cut as a new tag at our request so this pins
  to something reproducible instead of a moving branch. The old Linux `sed`
  C-linkage patch is no longer needed as of `v2.0a` (headers now declare
  `extern "C"` natively).
- Verified ✅ Linux, ✅ Windows.

## FLAC / WAV (`flac`)

- **Library**: [xiph/flac](https://github.com/xiph/flac).
- **Linux**: system `libFLAC.so` (no plugin build needed). **Windows**:
  `libFLAC_dynamic.dll` (cmake+mingw-w64, multithreading disabled to simplify the
  cross-compile — irrelevant for this use case, which processes one stream at a time).
- Verified ✅ Linux, ✅ Windows.

## WavPack / WAV (`wavpack`)

- **Library**: [dbry/WavPack](https://github.com/dbry/WavPack).
- **Linux**: system `libwavpack.so.1` (no plugin build needed). **Windows**:
  `wavpackdll.dll` (cmake+mingw-w64).
- Unlike FLAC, xtool's own changelog only ever mentioned WavPack as an *external
  plugin transfer target* (0.8.6) — ytool built it as a genuine first-class codec
  instead. See [Changelog](Changelog#beyond-the-changelog).
- Verified ✅ Linux, ✅ Windows.

## Raw LZMA1 (`-mlzma`)

- **Library**: LZMA SDK (Igor Pavlov, public domain), 19.00 — statically linked
  (`contrib/LZMADelphi`, same amalgamation pattern as LZ4/ZSTD), not a plugin.
  `contrib/build-native-linux.sh` downloads it from the official 7-zip.org
  distribution and extracts it with `7z`/`7za` (needs p7zip installed). Pinned
  to 19.00: from 20.xx onward `LzmaEnc.c` references `MatchFinderMt_*` symbols
  unconditionally, breaking the single-threaded (`_7ZIP_ST`) build this codec
  uses; 19.00 still guards them behind `#ifndef _7ZIP_ST`.
- Detects the classic 13-byte raw-LZMA1 header (5-byte props + 8-byte
  little-endian uncompressed size) embedded anywhere in a file — this is a
  genuinely new codec, not a recreation of an xtool feature; xtool never had
  raw-LZMA1 stream detection.
- Handles **both** real header conventions: a known uncompressed size (the
  classic standalone `.lzma` file convention), and the "unknown size, decode
  until the embedded end-of-stream marker" convention that `xz --format=lzma`
  and Python's stdlib `lzma` module actually produce by default. `LzmaLib.h`'s
  own `LzmaCompress`/`LzmaUncompress` can't control or detect the end marker,
  so two small wrappers were added on top (`LzmaCompressEx`,
  `LzmaDecodeToEndMark`, in `lzmadelphi.c`).
- `dictSize`/`lc`/`lp`/`pb` are always taken verbatim from the stream's own
  header, so re-encoding targets the exact same properties. The format doesn't
  record which encoder "level" produced the stream (it only affects the match
  finder), so 7 candidate levels are tried — same guess-and-verify approach as
  `lz4hc`'s compression-level search — falling back to a binary patch if none
  reproduce the stream byte for byte.
- Verified with real streams from both `xz --format=lzma` and Python's `lzma`
  module (not just synthetic data), both header conventions, plain and
  patch-fallback paths. ✅ Linux, ✅ Windows.
- Windows build gotcha: `Alloc.c` compiles `BigAlloc`/`MidAlloc` (dead code —
  nothing calls them, only the malloc-based `g_Alloc` is ever used) under
  `#ifdef _WIN32` with no opt-out, and their `VirtualAlloc`/`VirtualFree`
  calls pull in a kernel32 import FPC's `{$L}`-linked-object model can't
  resolve at link time. Fixed by redirecting them to `malloc`/`free` via
  preprocessor macros in `lzmadelphi.c` (defined after its own
  `#include <windows.h>`, so the real prototypes aren't clobbered) rather
  than patching the vendored SDK file.

## fast-lzma2 (final-stage compressor, `-l#`)

- **Library**: fast-lzma2 **1.2.0** from
  [YadeWira/ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2), the
  maintained fork of [conor42/fast-lzma2](https://github.com/conor42/fast-lzma2) (since
  2026-11-25). Its `fast-lzma2/` folder is the `FL2_*` library ytool loads; the `uf-lzma2`
  line at the repo root has a renamed `UF2_*` API and is not used. Built like its
  Makefile: hidden visibility (only `FL2_*` exported) and the x86-64 assembler decoder
  on Linux and Windows x64. Compared with the previous conor42 build: identical `.pmp`
  bytes at `-l1/3/5/9/10` on four inputs and all four encode/decode pairings round-trip,
  on Linux and on real Windows 10 x64 and x86.
- Not selected via `-m` — it's the internal engine behind `precomp`'s `-l#` flag,
  applied as a final compression pass over whatever `-m` already produced.
- **Linux**: `libfast-lzma2.so`. **Windows**: `fast-lzma2.dll` (`-DFL2_DLL_EXPORT=1`,
  imports only `KERNEL32` and `msvcrt`).
- Verified ✅ Linux, ✅ Windows.

## Deduplication, in-memory (`-dd`)

- No external dependency — implemented directly in `PrecompMain.pas`.
- Works identically on both platforms with no extra setup.
- Verified ✅ Linux, ✅ Windows.

## Deduplication, external (`-dd<N>`, srep)

> **Not included since 2026-11-25.** SREP's sources say "All rights reserved", so this
> repository no longer contains its source, patches or binaries. They live in
> [YadeWira/srep-builds](https://github.com/YadeWira/srep-builds) (personal builds, rights
> with Bulat Ziganshin). ytool still runs an `srep64`/`srep.exe` you place next to it; the
> notes below describe that build and how ytool calls it. Paths that used to be
> `vendor/srep/` and `contrib/patch_srep*.py` are now in srep-builds.

- **Library**: [Intensity/srep](https://github.com/Intensity/srep), the reference
  implementation — 3.93a beta, frozen since 2014, pinned to commit `48f4b97`. This
  port moved to [omega-srep](https://github.com/YadeWira/omega-srep) for a while to
  escape a real cross-architecture bug (a win64-encoded `-dd1` stream failed its own
  checksum on the win32 build) and then **moved back**, because that bug was
  root-caused to this source rather than to anything a fork could fix: `vmac.c`'s
  `__i386__` branch never defines its own `ADD128`/`MUL64`/`PMUL64`, so the 32-bit
  build falls through to the generic portable-C fallback, which `-O2`+ strict
  aliasing is entitled to break. See
  [Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
  for the full investigation.
- **Vendored, not cloned.** The tree lives in `vendor/srep/` (52 files) rather than in
  `contrib/.csrc/`: it is frozen upstream, it needs four local patches, and it is the
  only dependency this project may want to modify instead of just calling. The build
  copies it to a scratch dir, applies `contrib/patch_srep.py` there and compiles that,
  so `vendor/srep/` stays pristine and the patches remain a visible diff.
- **Seven local patches are required and none exists upstream** (the first four come from
  omega-srep's history; the last three are `ytool`'s own, documented in
  `vendor/srep/TOOL-FIXES.md`):
  1. `"rm"`→`"qm"` plus a defensive `"cc"` clobber on the inline-asm CRC32 in
     `hashes.cpp`. On i386 the original does not even compile — only eax/ebx/ecx/edx
     have 8-bit sub-registers, so the "r" alternative can fail with *unsupported size
     for integer register*.
  2. `VHash::compute` storing through a `uint64_t*` cast on an unaligned buffer. Same
     store on x86, so no output change; UBSAN-clean.
  3. The VMAC fix above — the cross-architecture bug itself.
  4. `nh_16_func`'s `mp`/`kp`/`nw` declared read-write instead of read-only. The asm
     advances esi/edi and decrements ecx, so `-fipa-ra` could skip reloading ecx
     between the two back-to-back calls `VMAC_TAG_LEN==128` always makes; ecx arrived
     as 0 and the MMX copy loop ran off the buffer (i686 SIGSEGV).

  5. `SREP_SEED_HEX`: a fixed VMAC key, because two identical runs otherwise produce
     different bytes (`systemRandomData()` + `time()`). Without it a `.pmp` cannot be
     reproduced, two builds cannot be diffed, and no archive can be pinned by hash. It
     is an env var rather than a flag because srep's parser is one prefix-matching
     if-chain. Not a weakening: the seed is in the archive header anyway.
  6. **`-m5` crashed** (SIGSEGV/SIGABRT, no message) on inputs with two overlapping
     duplicated ranges. ASan: heap-buffer-overflow in `SliceHash::prepare_buffer` —
     the outer loop advances `L` bytes per entry without checking the trailing partial
     chunk, and `h` is indexed by an absolute file position while allocated for
     `filesize/L` entries (measured: wanted entry 45056 of 12890). Both bounds enforced;
     a chunk that does not fit is simply not hashed, which can only cost a missed match
     check, never accept a wrong one.
  7. `-dd9` and friends produced a **34-byte `.pmp` and exit 0**, because the digit of
     `-dd` is srep's method number and srep only has 1..5. Now rejected while parsing.

  The first four came from [omega-srep](https://github.com/YadeWira/omega-srep)'s
  history; `vendor/srep/OMEGA-IMPROVEMENTS.md` records which of its changes were taken,
  which were deliberately not (the `-dup` layer, the v5/v6/v7 formats, the rewrites, the
  new CLI surface) and why.
- **The encode method is `-m<N>f`, and that "f" is load-bearing.** The bare `-m<N>`
  form writes an index-LZ footer the decoder reaches by *seeking* to end-of-file,
  which is impossible on the stdin pipe `DecChunk` gives it — every decode then fails
  with `ERROR! Not found SREP compressed file footer in file -`. Future-LZ keeps the
  footer in the stream. Measured across every method: **every** `f` and `o` variant
  (`-m0f` … `-m5o`) round-trips through a pipe, and only the suffix-less `-mN` forms
  fail. Earlier revisions of this page said only `-m1f`/`-m1o` worked; that was a
  measurement taken before the rest of the matrix was run, and it is wrong.
  Future-LZ also costs a scratch file (it re-reads its input, so stdin compression
  writes `srep-data.tmp` in the working directory; `-temp=` relocates it)
  and is marginally smaller (123,592 vs 123,620 bytes for the same 360 KB input).
  **The method matters more than the suffix.** Measured on a 16 MB slice of real
  binaries: `-m1f` 47.3%, `-m3f` 37.1%, `-m4f` 35.8%, `-m5f` 35.2% — the last one in
  the same time and with *less* memory than `-m1f` (18 MB vs 33 MB). `-dd<N>` already
  selects the method directly, so `-dd5` is `srep -m5f` and costs nothing extra.
- **The scratch file is named per worker.** `ytool` passes
  `-temp=<helper>.tmp<worker-index>`, so parallel `-dd` workers never share one
  scratch file and nothing is left in the user's working directory. Before this,
  future-LZ wrote a fixed `srep-data.tmp` into the CWD.
- **Linux**: `srep64`. **Windows**: `srep.exe`/`srep-x86.exe`. Upstream kept only the
  Unix half of its threading backend, so `contrib/srep-win32/` (adapted from the
  public-domain LZMA SDK) is copied into the clone before each Windows build. Still
  needs a filename-case shim for `<ShObjIdl.h>` (mingw-w64 ships it lowercase) — see
  [Build System Internals](Build-System-Internals#srep-windows-port-superseded-twice-now-back-on-upstream).
- **Breaking both ways**: omega-srep wrote `OSRP` magic and `.osr` payloads; this
  writes `SREP`. A `.pmp` carrying an omega-srep `-dd1` sub-stream cannot be decoded
  by this build, and one made by this build cannot be decoded by an omega-srep-era
  binary.
- If the `srep64`/`srep.exe`/`srep-x86.exe` binary isn't present next to `ytool`,
  `-dd<N>` falls back to in-memory dedup rather than failing — always reversible
  either way — and since this cycle it **says so**: `aviso: el dedup externo (-dd1)
  necesita "srep" junto a ytool; se usara dedup en memoria (-dd).` Before, the only
  hint was the number of stages in the size summary.
- **srep's own exit codes** (for anything wrapping `ytool` that in turn cares about
  srep's outcome specifically): `0` success, `2` command-line error, `3` I/O error,
  `4` compression/corruption error, `5` out of memory. ytool itself only checks for
  `0` vs. non-zero. A non-zero here is exactly what a missing `-d`, a non-existent
  input, or an unpatched 32-bit build looks like.
- **Threading**: `-t#` (ytool's own thread-count flag) is forwarded to `srep` as its
  own `-t`, but split across however many `srep` subprocesses are concurrently active
  (one per ytool stream-worker currently inside a `-dd<N>` codec) rather than handed
  to each one in full — avoids oversubscribing when several workers hit dedup streams
  at once.

## Closed / unavailable codecs

### Oodle

- **`-m` names** (registered, but require the codec to be active): `lzna`, `kraken`,
  `mermaid`, `selkie`, `hydra`, `leviathan`.
- Proprietary (RAD Game Tools / Epic). No library ships with `ytool` — the *loader* is
  open-source and ready (`imports/OodleDLL.pas`, plus a `0.9.6`-recreated `-oodl#`
  multi-library-attempt loader), but it stays permanently dormant unless you legally
  supply your own `oo2core`/`oo2ext` DLL/`.so` via `-oodle<path>` or by placing it next
  to the binary. Investigated whether an open-source encoder exists that could replace
  this entirely: it doesn't — the only open reimplementations decode-only or are pinned
  to one specific Oodle version's bitstream (not general enough to round-trip arbitrary
  real-world Oodle streams), so a self-contained open build is not possible.

### TAK

- No open-source **encoder** exists anywhere — only a reverse-engineered decoder
  (in FFmpeg). Since `decode(precomp(x))==x` requires re-encoding to verify, and there
  is nothing to re-encode with, TAK cannot be supported in an open build at all,
  period — not even in a dormant/loader-ready state like Oodle.

### `jojpeg`

- Registered as a codec name in `precompressor/PrecompMedia.pas`'s `MediaCodecs` array,
  but no known public source exists for the actual `jojpeg_dll`/`jojpeg_dll.dll`
  library it would load — same situation as Oodle (dormant, no library ships), except
  there's no legal path for a user to supply one either, since it isn't clear the
  library is legitimately obtainable at all.
