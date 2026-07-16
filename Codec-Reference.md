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

- **Library**: liblz4, **built into the binary itself** as a native C object on both
  platforms (not dynamically loaded, unlike most other codecs) — see
  [Installation and Building](Installation-and-Building#runtime-library-resolution).
- Verified ✅ Linux, ✅ Windows.

## Zstandard (`zstd`)

- **Library**: libzstd, also built into the binary as a native object.
- Verified ✅ Linux, ✅ Windows.

## LZO (`lzo1x`, `lzo2a`, `lzo1c`)

- **Library**: [Oberhumer LZO](https://www.oberhumer.com/opensource/lzo/) 2.10.
- **Linux**: system `liblzo2.so.2`. **Windows**: `lzo2.dll` (cross-compiled from the
  official tarball).
- A regression fixed this session: `LZORestore`'s `lzo1c` branch had a copy-paste bug
  calling `lzo2a_999_compress` instead of `lzo1c_999_compress` (the two produce
  different bitstreams, so decode could never round-trip an `lzo1c` stream correctly).
  Fixed and verified against the real library.
- Verified ✅ Linux, ✅ Windows.

## JPEG — packJPG (`packjpg`)

- **Library**: [packJPG](https://github.com/YadeWira/packJPG) — the `ytool` author's
  own fork (pinned to tag `v4.0f`), **not** the original [packjpg.encode.su](http://packjpg.encode.su)
  release; built from that fork by `contrib/build-plugins-linux.sh`/`-windows.sh`.
  Licensed LGPL v3 in the fork —
  see [Licensing and Third-Party Attribution](Licensing-and-Third-Party-Attribution#copyleft-components-fastmm4-avx-and-packjpg)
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

- **Library**: [conor42/fast-lzma2](https://github.com/conor42/fast-lzma2).
- Not selected via `-m` — it's the internal engine behind `precomp`'s `-l#` flag,
  applied as a final compression pass over whatever `-m` already produced.
- **Linux**: `libfast-lzma2.so`. **Windows**: `fast-lzma2.dll` (`-DFL2_DLL_EXPORT=1`).
- Verified ✅ Linux, ✅ Windows.

## Deduplication, in-memory (`-dd`)

- No external dependency — implemented directly in `PrecompMain.pas`.
- Works identically on both platforms with no extra setup.
- Verified ✅ Linux, ✅ Windows.

## Deduplication, external (`-dd<N>`, srep)

- **Library**: [omega-srep](https://github.com/YadeWira/omega-srep). Was
  [Intensity/srep](https://github.com/Intensity/srep) — migrated after a real
  cross-architecture bug in that (frozen, unmaintained since 2014) upstream: a
  win64-encoded `-dd1` stream failed its own checksum decoded on the win32
  build. omega-srep is actively maintained by the same author; the bug (a GCC
  strict-aliasing miscompile of VMAC's 32-bit fallback, isolated entirely
  outside ytool) was found and fixed upstream during this migration. See
  [Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
  for the full investigation.
- **Linux**: `osrep64`. **Windows**: `osrep.exe`/`osrep-x86.exe` — unlike the old
  Intensity/srep fork, omega-srep already ships its own Win32 threading backend and
  properly gates out the LZMA-SDK `Handle.h` stub for MinGW builds, so ytool no longer
  needs to provide either shim itself (the from-scratch Win32 port this page used to
  describe is gone along with the old dependency). Still needs a filename-case shim
  for `<ShObjIdl.h>` (mingw-w64 ships it lowercase) — see
  [Build System Internals](Build-System-Internals#srep-windows-port).
- **Breaking change**: omega-srep's on-disk format is a deliberate clean break from
  upstream srep (`.osr` extension, `OSRP` magic bytes instead of `SREP`) — any `.pmp`
  made with `-dd1` before this migration can no longer be decoded. The CLI ytool
  actually uses (`-m<N>f`, `-d`, stdin/stdout piping via `-`) is unchanged.
- If the `osrep64`/`osrep.exe`/`osrep-x86.exe` binary isn't present next to `ytool`,
  `-dd<N>` silently falls back to in-memory dedup rather than failing — always
  reversible either way.
- **osrep's own exit codes** (for anything wrapping `ytool` that in turn cares
  about `osrep`'s outcome specifically): `0` success, `2` command-line error,
  `3` I/O error, `4` compression/corruption error, `5` out of memory. ytool
  itself only checks for `0` vs. non-zero.
- **Threading**: `-t#` (ytool's own thread-count flag) is forwarded to `osrep`
  as its own `-t`, but split across however many `osrep` subprocesses are
  concurrently active (one per ytool stream-worker that's currently inside a
  `-dd<N>` codec) rather than handed to each one in full — avoids
  oversubscribing when several workers hit dedup streams at once.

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
