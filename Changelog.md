# Changelog

Two categories on this page: items **recreated from xtool's own published notes**
(post-`0.7.9`, since that's where `ytool` starts from — see
[Relationship to xtool](Relationship-to-xtool)), and fixes/work that are **ytool's
own**, not from any xtool release note.

## Recreated from xtool's published notes (0.8.0 → 0.9.7)

### 0.8.0 / 0.8.3 — deduplication performance
Decode-side dedup made up to **4.7× faster** by removing a per-chunk memory-limit
recheck that ran on every duplicate stream (now checked once per decode session
instead); encode-side dedup's internal array growth pattern fixed to avoid repeated
reallocation.

### 0.8.2 — `ceil`/`floor` in the expression parser
Added to `contrib/ParseExpression` so size expressions (e.g. in `-c#`/`-dm#` etc.) can
use these functions.

### 0.8.5 — `-X` (extract only unprocessed streams)
An undocumented variant of `-x<dir>` — see
[CLI Reference](CLI-Reference#undocumented-flags-present-in-source-not-printed-by---help).

### 0.8.6 / 0.9.1 — reassign-stream fixes
Fixed a recursion-guard gap on the *transfer* fallback path (a plugin-requested
codec handoff could recurse indefinitely under certain conditions, unlike the
already-guarded `-r` reassign path) and an uninitialized-variable read in the same
area. See [Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract) for
how reassign/transfer fit into the overall fallback chain.

### 0.9.0 — lzo hardening
Buffer-sizing and error-code-handling fixes in the LZO codec path, including the
`lzo1c`/`lzo2a` copy-paste bug described in
[Codec Reference](Codec-Reference#lzo-lzo1x-lzo2a-lzo1c).

### 0.9.1 — removed the `recompress stream` feature
A feature that was fully removed upstream; recreated by removing the corresponding
code path here too rather than leaving dead functionality behind.

### 0.9.2 — three low-memory levels
`-lm1`/`-lm2`/`-lm3`, trading memory usage for speed at increasing severity.

### 0.9.6 — stream-coverage telemetry, `-oodl#`
Added a percentage figure showing how much of the input ended up covered by detected
streams, and the `-oodl#` multi-library-attempt loader for Oodle — see
[Codec Plugin System](Codec-Plugin-System#oodle-as-the-dormant-by-design-case-study).

### 0.9.7 — reassign moved `-a` → `-r`
The reassign-stream flag changed letter upstream; recreated identically. (This also
happened to be exactly the flag letter freed up by removing `recompress stream` in
`0.9.1` above — a coincidence that made the recreation trivial.)

## Not applicable to an open build

**`-mzstd=zstd147`-style library-variant pinning syntax** — this needs proprietary
multi-DLL infrastructure (picking between several installed versions of a single
closed-source library) with no meaningful open equivalent; there's nothing to pin
between when there's only one open build of each library.

## Beyond the changelog: ytool's own fixes

None of the following came from an xtool release note — these were found and fixed
during this port itself.

### Two dead CLI commands removed
`patch` and `archive` were listed in `--help`'s command list but had **no dispatch
handler anywhere** in `ytool.dpr` — running either did nothing at all, silently. Removed
entirely rather than left as misleading dead entries.

### Windows `WriteLine` headless-pipe bug
`WriteLine` (used for every status/error message) called `WriteConsole()` directly on
Windows, which requires a **real console handle**. Under any redirect, pipe, or
non-interactive SSH session, that handle is a file/pipe instead — `WriteConsole` then
fails silently (no exception, no output, and the process still exits `0` as if
everything worked). Fixed by switching to `WriteLn(ErrOutput, S)` (the same call the
Unix branch already used), which works identically with a real console and also
works redirected.

### WavPack built as a first-class codec
xtool's own changelog only ever mentioned WavPack as an *external plugin transfer
target* (`0.8.6`) — never a codec you could select directly via `-m`. `ytool` built it
as a genuine first-class codec instead (see
[Codec Reference](Codec-Reference#wavpack--wav-wavpack)), since no open-source TAK
encoder exists to pair with the other half of that changelog item.

### srep ported to Windows
`srep`'s Win32 threading backend was entirely missing from the upstream
[Intensity/srep](https://github.com/Intensity/srep) fork (only the Unix side was
kept) — ported from scratch, adapted from the public-domain LZMA SDK's equivalent
implementation. Full story in
[Build System Internals](Build-System-Internals#srep-windows-port).

### New codec: raw LZMA1 stream detection (`-mlzma`)
xtool never had this — not a recreation, a new addition. Detects and recompresses
raw LZMA1 streams (the classic 13-byte-header format used by standalone `.lzma`
files and what `xz --format=lzma` embeds) found anywhere inside a file, verified
against real streams from both `xz` and Python's `lzma` module. See
[Codec Reference](Codec-Reference#raw-lzma1--mlzma).

### `CPU64BITS` → `CPU64`: a latent bug on every 64-bit build, found while porting to i386
`CPU64BITS` was never a real FPC conditional-compilation symbol (the correct one is
`CPU64`, along with `CPUX86_64`/`CPUAMD64`) — confirmed empirically with an isolated
test program. This meant every `{$IFDEF CPU64BITS}` in the codebase had silently
always taken the **32-bit** `{$ELSE}` branch, even on 64-bit Linux and Windows
builds, for the entire life of this port. Concretely, on every 64-bit build shipped
so far:
- `YTOOL_MEMLIMIT` was capped at `$60000000` (1.5GB) instead of the intended 64-bit
  ceiling.
- The `-p` (I/O cache percentage) argument was silently ignored — `CACHE` was
  always forced to `0`.
- The block that upgrades to the `srep64` binary (real dedup engine) was skipped;
  `srep`'s dedup always ran through the "reversible but no real coverage" fallback
  path instead, matching a documented fallback pattern the regression suite never
  flagged as a failure (it's designed to tolerate that fallback).

Fixed across `common/Utils.pas`, `precompressor/PrecompMain.pas`,
`imports/OodleDLL.pas` (a fourth, unrelated site: the Oodle DLL suffix always
resolved to `_win32.dll` instead of `_win64.dll`). Verified: clean rebuild + full
regression suite (378 OK, 0 FAIL) after the fix.

### `ytool` now builds and runs on Windows x86 (32-bit, i386-win32) — full plugin coverage, released
Not a recreation — xtool's original Delphi build did target 32-bit, but this is a
fresh port to FPC's i386-win32 target. Verified under WOW64 on the existing Win7
SP1 x64 test VM: genuine PE32 (not PE32+) executable. **All 11 codecs** now have
a real i686 build — zlib, lz4, zstd, LZMA (static, `{$L}`-linked) plus packpng,
lzo1x, packjpg, brunsli, packmp3, wavpack, preflate, and FLAC (DLL plugins,
cross-compiled with `contrib/build-plugins-windows-x86.sh`) — and **10 of the
11** are verified bit-exact in a real cross-architecture round-trip (encode
with the already-shipped 64-bit build, decode with the new 32-bit one). The one
exception, `-mflac`, has a narrower one-directional cross-architecture
limitation — see [Known Issues & Limitations](Known-Issues-and-Limitations#-mflac-one-directional-32-bit64-bit-cross-architecture-incompatibility).

See [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)
for the FPC-specific linking bugs this surfaced along the way (none of them
32-bit-specific in cause, just never exercised until win32 actually linked for
the first time) and `contrib/winbuild-x86.ps1` / `contrib/build-native-windows-x86.sh`
/ `contrib/build-plugins-windows-x86.sh` to build it yourself. A prebuilt
`ytool-windows-x86.zip` is now on the [Releases page](Releases-and-Downloads).

Also fixed along the way: `zlib1.dll` (both 32- and 64-bit) was previously of
undocumented origin — didn't match either mingw-w64 host copy's size, and no
build script referenced it. Now built from source (zlib 1.3.1) in both
`build-plugins-windows.sh` and `build-plugins-windows-x86.sh` — reproducible,
verified bit-exact on both architectures.
