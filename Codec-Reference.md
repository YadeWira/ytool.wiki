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

- **`-m` names**: `zlib`, `preflate`, `png`
- **`reflate` was removed in 0.9.9a.** It needed `RAW2HIF_DLL.DLL` and
  `HIF2RAW_DLL.DLL`, which nothing in this repo builds and which have no known public
  source, so it was always disabled and reported `0 / 0` on the same deflate streams
  where `zlib` and `preflate` report `6 / 6`. (xtool 0.9.9 ships both DLLs; they are
  not redistributable here.) Its codec number (slot 1 in `PrecompZLib`) stays reserved,
  and `-mreflate` now exits 1 with `Method 'reflate' not found`, like any unknown
  method; before, it was accepted and did nothing. `imports/ReflateDLL.pas` is deleted.
- **Library**: zlib (system, always available); [deus-libri/preflate](https://github.com/deus-libri/preflate)
  improves reconstruction of raw-deflate streams from *any* encoder's settings, not
  just zlib's own.
- **PNG** isn't a separate compression library — it's zlib/preflate applied to a PNG
  file's `IDAT` chunk stream specifically.
- **Linux**: `libz.so.1` (system) + `libpreflate.so` (plugin build). **Windows**: zlib
  built into the binary + `preflate_dll.dll`.
- Verified ✅ Linux, ✅ Windows.

## PNG family (alternative) — packPNG (`packpng`, removed)

- **Removed in 0.9.9a.** [packPNG](https://github.com/YadeWira/packPNG) (preflate +
  WebP-lossless on the un-filtered pixels, for PNG, APNG, JNG and MNG) is no longer part
  of ytool. Its successor is [PPA](https://github.com/YadeWira/PPA), `-mppa` since 0.9.9s.
- packPNG was a whole codec module (`PrecompPackPNG.pas`), and a module's position in
  the `Codecs` array is stored in every stream header. So the module was replaced by
  `precompressor/PrecompReserved.pas`, a module that does nothing (no names, `Init`
  returns `False`) and only holds the slot, so no later module is renumbered.
- `imports/PackPNGDLL.pas` is deleted; `packpng.dll` / `libpackpng.so` are no longer
  downloaded or shipped. `-mpackpng` is now an unknown method (`Method not found`,
  exit 1). `.ytp` files made with `-mpackpng` do not restore with this build.
- The classic `-mpng` above (zlib + preflate on a PNG's `IDAT` stream) is unaffected.

## LZ4 (`lz4`, `lz4hc`, `lz4f`)

- **Library**: liblz4, **loaded dynamically** by `imports/LZ4DLL.pas` — `liblz4.dll` on
  Windows, `liblz4.so` shipped next to the binary on Linux, falling back to the system
  `liblz4.so.1` only as a last resort. (An earlier version of this page said liblz4 was
  built into the binary. There *is* a native lz4 object linked in, but it serves only the
  internal prefetch cache; no codec reconstructs streams through it.) **1.11.1** since
  0.9.9a (before: commit `0774d05`, 1.10.0 + a read-out-of-bounds fix). 1.11.1 differs
  from 1.10 in fast mode, HC levels 1, 2 and 10–12: `.lz4` files written by lz4 1.10 at
  `-1` (CLI default) or `-12` are now stored literally, files from 1.11.1 reproduce at
  every level tried, `-3`..`-9` reproduce from either. Same `.ytp` bytes on Linux and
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
- **`-mlz4` / `-mlz4hc` (raw blocks)** need the decompressed block size, as in xtool:
  `-mlz4:s64kb`. A raw block carries no size, so the scanner decodes until it has
  produced exactly `s` bytes (16 MB by default) and only then has a candidate; without
  `s` they report `0 / 0`. An earlier version of this page took that for a bug ("not
  even detection, not yet diagnosed"); it is not one. Measured on six 64 KB raw blocks
  written by the lz4 library: with `s64kb` the scanner finds the 4 whose first token is
  in the `$F0..$F4` range it keys on, `-mlz4` processes 3 and `-mlz4hc` 1, every
  round-trip bit-exact.
- **Older lz4 (0.9.9m)**: lz4 1.11 changed its fast mode; what 1.7.5 to 1.10.0 wrote at acceleration
  1 (the same bytes in all of them, measured) does not come out of 1.11.1, and lz4hc's levels 9-10
  changed in 1.8.0 and 1.8.3. ytool links lz4 1.10.0's fast mode and 1.7.5's lz4hc as well
  (`contrib/LZ4Delphi/lz4legacy.pas`, each a private copy with only its wrapper global) and tries them
  when 1.11.1 does not rebuild a single-call stream; bit 28 of the option records it. Same bytes on
  x64 and x86 (1.10.0 on 32-bit built with byU32 instead of byPtr).
- **`-munity` (0.9.9m)**: Unity asset bundles (UnityFS, formats 6-8). The blocks are raw lz4/lz4hc with
  no header, so the scan above cannot find them; `-munity` reads the bundle's block table (stored or
  lz4-compressed, at the start or at the end) and adds each block as an lz4/lz4hc stream. lzma blocks
  are left alone. TUNIC (Unity 2020.3): 15,905 of 15,906 blocks; a Unity 2019.1 lz4hc bundle: 67 of 68.
- **`-lz4<path>` is repeatable** (xtool 0.9.9): each occurrence is a candidate, tried in
  order until one loads.

## Zstandard (`zstd`)

- **Library**: libzstd **1.6.0**, **loaded dynamically** by `imports/ZSTDDLL.pas` — not
  linked in, as an earlier version of this page said. Verified with `strace`. The zstd
  objects compiled into the binary are not what `-mzstd` uses.
- **Shipped since 2026-11-25** (`libzstd.so` / `libzstd.dll`, built by the
  `build-plugins-*` scripts from their own checkout, `contrib/.csrc/zstd-lib`). Before,
  no package carried it: Linux loaded the distro's `libzstd.so.1`, and on Windows
  `-mzstd` stored every stream literally (measured on the v0.9.8 x64 zip: `.ytp` = input
  + 50 bytes). Why 1.6.0: its output equals 1.5.7's in 264 of 264 cases measured (4
  inputs × levels 1–22 × checksum on/off, `ZSTD_compress2` and `ZSTD_compressCCtx`),
  while 1.5.2 differs in 189. So `.ytp` files made against a distro 1.5.7 still restore,
  and frames from a current `zstd` reproduce; frames written by 1.5.2 do not (they never
  did on a 1.5.7 system either). Checked on Linux and real Windows 10 x64 and x86: the
  same `.ytp` bytes on all three, each decoding the others'.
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

## JPEG, JPEG-LS, JPEG 2000 — PJA (`pja`)

- **Library**: [PJA](https://github.com/YadeWira/PJA) (MIT), packJPG's successor by the
  same author. Replaces packJPG since 0.9.9a. ytool uses PJA **0.9.22**'s released
  `libpja` binary, not a local build: `contrib/build-plugins-*.sh` download it from the
  GitHub release and check it against the SHA-256 in that release's `SHA256SUMS`.
- **Linux**: `libpja.so` (the release's `pja.so`, renamed like the other plugins).
  **Windows**: `pja.dll`, which imports only `kernel32`, `oleaut32` and `user32`.
- **C API** (`imports/PJADLL.pas`): `pja_compress` / `pja_decompress` / `pja_free`.
  Thread-safe; errors come back as return codes. `pja_compress` decodes its own output
  and compares it with the input before returning; `pja_decompress` checks the stored
  size and a BLAKE3 hash of the original, on top of ytool's own check. ytool passes the
  original size as `max_size` and calls it with 1 thread per stream.
- **Codec number**: `pja` has a new slot (6 in `PrecompMedia`). packJPG's slot (1) is
  kept reserved and empty, so a packJPG stream from an earlier pre-release can never
  reach PJA's decoder. Such `.ytp` files do not restore with this build.
- **What the scanner hands it** (`PjaCandidateSize` in `PrecompMedia`, since 0.9.9a):
  - **JPEG family** (`PjaJPEGSize`): JPEG, JPEG-LS (`SOF55`), lossless and 12-bit JPEG.
    It walks the markers by their lengths and, after each `SOS`, the entropy-coded data
    (JPEG: `FF 00` and the `RST`s are data; JPEG-LS: `FF` followed by a byte under `80`
    is data), up to the `EOI`. This is the same walk PJA's own filter does. Unlike the
    old detector it needs no quantization table (JPEG-LS and lossless JPEG have none)
    and does not stop at the first `FF D9` after the first scan.
  - **Raw JPEG 2000 codestreams** (`PjaJ2KSize`): `SOC` + `SIZ`, the main header's
    segments, then one tile-part after another by its `Psot`, up to the `EOC`. A
    codestream whose last tile-part has `Psot = 0` (runs to the `EOC`) gives no length
    to follow and is skipped, unless a `jp2c` box gives its size.
  - **JP2 / JPX / MJ2 / JPM box files** (`PjaJP2Size`): the signature box, then boxes by
    their length as long as they look like boxes; an `ftyp` box is required. A `jp2c`
    box with length 0 is measured through its codestream.
  - Candidates are capped at 256 MiB, PJA's own limit for one file.
  - A candidate only has to be a plausible cut: `pja_compress` refuses what it does not
    take and verifies what it does, so a wrong cut only leaves a stream raw.
  - When `-mpja` is enabled it is tried before brunsli.
- **Measured inside ytool**:
  - 76 real JPEG-LS / JPEG 2000 samples (`jls`, `j2k`, `j2c`, `jp2`, `jpx`, `jph`, `jhc`,
    `mj2`): the scanner finds all 75 that PJA takes; 64 are processed and 11 are left raw
    because PJA's output is larger than the input (small files). Every round-trip
    bit-exact. All 76 concatenated with noise: 78 candidates, 66 processed, round-trip
    bit-exact, identical `.ytp` at `-t1` and `-t4`.
  - 78 real JPEGs (80 files): PJA takes 69 streams and writes 72.66% of the
    input (61 and 76.54% with the old JPEG-only detector); packJPG 5.0f took 50 and
    wrote 80.81%; brunsli takes 47 and writes 79.71%. Every round-trip bit-exact.
- The FPU exception mask is set after the library loads — see
  [Codec Plugin System](Codec-Plugin-System).
- **packJPG is gone.** `packjpg_dll.dll` / `libpackjpg.so` are no longer built or
  shipped, `imports/PackJPGDLL.pas` is deleted, and `-mpackjpg` is an unknown method.
  xtool 0.9.9 also removed packJPG. History of what went with it: ytool used the
  author's packJPG fork (LGPL v3, last pinned at `v5.0f`, a security bump after `v5.0d`
  hung on 30 of 180 corrupt inputs). `PJGLock` kept each `init_streams` + convert
  pair atomic with respect to ytool's own buffers and output callback. On Windows the DLL was built with
  MinGW's win32 thread model, which faulted with `EAccessViolation` (`0xC0000005`) at
  process exit after a successful conversion; the posix model deadlocked instead (6 of
  6 times on Windows 10 19044), even with every call serialized. PJA's API is
  thread-safe and `pja.dll` imports only system DLLs.
- Verified ✅ Linux, ✅ Windows.

## JPEG (alternative) — brunsli (`brunsli`)

- **Library**: [google/brunsli](https://github.com/google/brunsli) (+ brotli, vendored
  as a build dependency), master `c18b962` (2026-09-10) since 0.9.9a, was `24bbf68`.
  Measured on 78 real JPEGs: both versions accept the same 30, 26 of them give identical
  bytes, the other 4 are 4 bytes larger with the new one, and every one decodes with the
  other version in both directions.
- **Linux**: `libbrunsli.so`. **Windows**: `brunsli.dll` (cmake+mingw-w64, linking only
  the library targets — the upstream test suite uses gtest and can't run cross-host,
  so it's excluded from the build entirely, not just skipped).
- Verified ✅ Linux, ✅ Windows.

## FLAC files (`poa`)

- Since 0.9.9y: whole `.flac` files, with their tags and covers, through
  [POA](https://github.com/YadeWira/POA) 0.6.0. (`flac` is something else: it compresses the WAV it finds.)
- About 7% smaller on POA's set of 19 real files; it depends on the audio. Slow: hundreds of KB/s a
  thread, and a file with many MB of metadata takes long.
- Damaged or cut files are taken up to their last whole frame.
- With the default `-c16mb`, ytool takes 16 to 32 MB of each file, depending on where it starts, and leaves
  the rest as it is; for longer files give a larger `-c`, such as `-c256mb`.

## MPEG audio (`pmpa`)

- Since 0.9.9v: MP3, MP2 and MP1 through [PMPA](https://github.com/YadeWira/PMPA) 0.9.1 (MIT, formats
  frozen since 0.9.0), the successor of packMP3 and packMP2. Inside the full build; `libpmpa.so` /
  `pmpa.dll` next to ytool-plugins. No options.
- A stream is a run of 3 or more frames of the same version, layer and sample rate, with the ID3v2 tag
  before it (covers included) and the ID3v1 tag after it. A run ends before a frame with a Xing, Info or
  VBRI header, where the next file starts.
- About 17% smaller; about 0.5 MB/s a thread compressing and 1 MB/s decoding.

## MP3 (`packmp3`, removed)

- **Removed in 0.9.9a**; use `-mpmpa` (above).
- Its codec number (slot 4 in `PrecompMedia`) is `pmpa`'s since 0.9.9v; PMPA checks its own
  data, so an old packMP3 stream is an error there, never wrong bytes. `imports/PackMP3DLL.pas` is deleted;
  `packmp3_dll.dll` / `libpackmp3.so` and the packMP2 build dependency are gone from the
  build scripts and the packages. `-mpackmp3` is an unknown method (exit 1), and `.ytp`
  files made with it do not restore with this build.
- History: ytool last used [YadeWira/packMP3](https://github.com/YadeWira/packMP3)
  (pinned at `v3.0f` when it was removed, built with packMP2's header), a successor fork
  of `packjpg/packMP3` v1.0g (MPEG-1/2/2.5 Layer III, all channel modes, CBR/VBR). Its
  IMDCT math needed the FPU exception mask set after loading, and on Windows its
  `pmplib_*` bodies were compiled out unless `-DBUILD_LIB` was passed.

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

- **Library**: LZMA SDK (Igor Pavlov, public domain), **26.06** since 0.9.9a (was
  19.00) — statically linked (`contrib/LZMADelphi/lzmadelphi.c`, same amalgamation
  pattern as LZ4/ZSTD), not a plugin. Fetched by `contrib/fetch-lzma-sdk.sh`, which the
  `build-native-*.sh` scripts source: one directory per version, the `.7z` archive checked
  against its SHA-256, extracted with `7z`/`7za` (needs p7zip), and the version read back
  from `7zVersion.h`. The old check was `[ -d lzma-sdk-ref ]`, which never updated an
  existing directory.
- **Output vs. 19.00**, measured with ytool's own parameter grid: normal mode (levels
  5–9, every lc/lp/pb/fb/dictionary tried) gives the same bytes as 19.00; fast mode
  (levels 0–4) differs in 30 of 213 cases. So fast-mode raw LZMA written by 7-Zip 19 or
  older no longer reproduces (it is stored literally, still lossless), and fast-mode
  streams from current 7-Zip do.
- **Amalgamation**: defines `Z7_ST` (single-threaded; with it `LzmaEnc.c` no longer
  references the multithreaded match finder, so `LzFindMt.c`/`Threads.c` stay out) and
  includes `LzFindOpt.c`. `CpuArch.c` is left out: on Windows it imports
  `GetModuleHandleA`/`GetProcAddress`/`IsProcessorFeaturePresent`, which a `{$L}`-linked
  object cannot resolve. `CPU_IsSupported_SSE41`/`AVX2`/`NEON` are stubbed to return
  False, which keeps the scalar hash-table normalization; the bytes are the same — the
  amalgamation matched the real SDK 26.06 in 213 of 213 cases. The earlier reason for
  staying on 19.00 (20+ needing `LzFindMt`/`Threads` even single-threaded) no longer
  applies.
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
  than patching the vendored SDK file. Since 26.06 `Alloc.c`'s `SetLargePageSize`
  also calls `GetModuleHandle`/`GetProcAddress`; both are macro-redirected the same
  way. On x86, `WinLibcShim` gained `_realloc` for the newer SDK.

## fast-lzma2 (final-stage compressor, `-l#`)

- **Library**: fast-lzma2 **1.2.0** from
  [YadeWira/ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2), the
  maintained fork of [conor42/fast-lzma2](https://github.com/conor42/fast-lzma2) (since
  2026-11-25). Its `fast-lzma2/` folder is the `FL2_*` library ytool loads; the `uf-lzma2`
  line at the repo root has a renamed `UF2_*` API and is not used. Built like its
  Makefile: hidden visibility (only `FL2_*` exported) and the x86-64 assembler decoder
  on Linux and Windows x64. Compared with the previous conor42 build: identical `.ytp`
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
     different bytes (`systemRandomData()` + `time()`). Without it a `.ytp` cannot be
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
  7. `-dd9` and friends produced a **34-byte `.ytp` and exit 0**, because the digit of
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
  writes `SREP`. A `.ytp` carrying an omega-srep `-dd1` sub-stream cannot be decoded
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

- Mermaid and Selkie share a decoder, and Hydra uses the others', so a stream does not say which codec wrote
  it. Since 0.9.9z ytool tries each stream with every codec asked for that can write it; before, use
  `-mselkie` without `-mmermaid`, and `-mhydra` alone.

### TAK

- No open-source **encoder** exists anywhere — only a reverse-engineered decoder
  (in FFmpeg). Since `decode(precomp(x))==x` requires re-encoding to verify, and there
  is nothing to re-encode with, TAK cannot be supported in an open build at all,
  period — not even in a dormant/loader-ready state like Oodle.

### `jojpeg` (removed)

- Removed in 0.9.9a. It was registered as a codec name in `PrecompMedia`, but no source
  or binary for the `jojpeg_dll` library it would load exists anywhere, so it never
  loaded. Its codec number (slot 3 in `PrecompMedia`) stays reserved, `imports/JoJpegDLL.pas`
  is deleted, and `-mjojpeg` now exits 1 with `Method 'jojpeg' not found`; before, it was
  accepted and did nothing.
