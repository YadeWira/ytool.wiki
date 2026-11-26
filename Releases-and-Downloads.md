# Releases and Downloads

All releases are on the [GitHub Releases page](https://github.com/YadeWira/ytool/releases).

## Current release: `v0.9.9a`

Published 2026-11-26 as a regular release (`v0.9.7` and `v0.9.8` were pre-releases), from
commit `7553e02`. The first release measured against xtool 0.9.9; what it brings:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9a) and the
[Changelog](Changelog).

- **`ytool-linux-x64.tar.gz`**: `ytool` and the codec libraries it loads (`libpja.so`,
  `libbrunsli.so`, `libpreflate.so`, `liblz4.so` 1.11.1, `libzstd.so` 1.6.0,
  `libfast-lzma2.so`). zlib, LZO, FLAC and WavPack come from the system.
- **`ytool-windows-x64.zip`** and **`ytool-windows-x86.zip`**: `ytool.exe` and every codec
  DLL (zlib 1.4, LZO, PJA, brunsli, preflate, lz4, zstd, FLAC, WavPack, fast-lzma2). Windows
  7 or later. The DLLs import only system DLLs (checked by `contrib/package-release.sh`).
- **Not included**: srep (`-dd1`..`-dd5` use it if it is next to ytool; builds at
  [srep-builds](https://github.com/YadeWira/srep-builds)) and Oodle (proprietary).

**Not compatible with earlier releases' files**: a `.ytp` (formerly `.pmp`) made by
`v0.9.7` or `v0.9.8` is not promised to decode with `v0.9.9a`. See
[Precomp File Format](Precomp-File-Format).

How it was checked before publishing: the full regression suite in strict mode (501/501,
every codec required to process streams), a smoke test of the extracted Linux package that
compares each codec's output with a literal store, and on real Windows 10 and Windows 7 (x64
and x86) the same files gave the same `Streams:` counts and byte-identical `.ytp` files as
Linux, each decoding the others'. The one exception is documented: on x86, an lz4 fast-mode
frame written by a 64-bit lz4 is stored as it is, and a 64-bit `.ytp` holding one does not
decode there (exit 1, never wrong data).

### Verification

All three archives were independently tested with real bit-exact round-trips
(`precomp` then `decode`, byte-compared against the original) for every codec
listed in [Codec Reference](Codec-Reference) — the Windows builds specifically
on an actual Windows VM (windows-x86 via WOW64), not just cross-compiled and
assumed to work. For windows-x86 specifically, verification means a real
cross-architecture round-trip: encoding with the already-shipped 64-bit build,
decoding with the 32-bit one, byte-compared.

**What "verified" means in this wiki, corrected.** This paragraph used to end:
*"'Verified' in this wiki always means this, not 'it compiled.'"* — defining verification
as a bit-exact round-trip, for every checkmark on every page. That definition is not
enough, and it failed in practice. A codec that cannot reproduce a stream stores it
literally, and a literal store round-trips perfectly, so **a codec that does nothing passes
a round-trip test**. `-mzstd` was "verified" under this definition while detecting every
CLI-written frame and processing none.

"Verified" now means two things: the round-trip is bit-exact, **and** the codec actually
engaged — it processed streams, checked in the test suite by a minimum per codec, and in a
packaged release by comparing each codec's output size against what a literal store would
produce. Checkmarks older than that correction were earned by round-trip alone; the ones
that turned out wrong are corrected on their pages.

## Choosing a build

Prebuilt binaries above are the fastest way to get running. If you need to build from
source (a different architecture, or to audit exactly what's in the binary yourself),
see [Installation and Building](Installation-and-Building).

## Version numbering

Version numbers track xtool's own (closed-source) releases: `v0.9.7` and `v0.9.8` match
the xtool versions this recreation had caught up to. From 0.9.9 on, a letter counts ytool's
own releases against the same xtool version: `v0.9.9a`, then `v0.9.9b`. That is now a decision, not an open
question: `ytool` follows xtool's published changes as closely as an open build allows,
currently working through `0.9.9` — see [Changelog](Changelog) for what is recreated,
what is pending, and what is out of scope by design.
