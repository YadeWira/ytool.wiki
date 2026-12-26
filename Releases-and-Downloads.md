# Releases and Downloads

All releases are on the [GitHub Releases page](https://github.com/YadeWira/ytool/releases).

## Current release: `v0.9.9am`

Published 2026-12-26 from commit `d46dc74`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9am), [Changelog](Changelog).

`decode`'s bar no longer waits at 100%, and errors are clearer; the same formats.

### `v0.9.9al`

Published 2026-12-26 from commit `5bf109c`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9al), [Changelog](Changelog).

Less memory for photos (PJA 0.9.23); the same formats.

### `v0.9.9ak`

Published 2026-12-26 from commit `43dcc41`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ak), [Changelog](Changelog).

Faster `-mfsb` with less memory (POA 0.7.1), and clear errors when there is no memory left.

### `v0.9.9aj`

Published 2026-12-26 from commit `8f6cb12`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9aj), [Changelog](Changelog).

`-osrep:m7`, for data that is almost the same. A `.ytp` made with it needs 0.9.9ai or later to decode.

### `v0.9.9ai`

Published 2026-12-26 from commit `48ae2f1`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ai), [Changelog](Changelog).

`decode` keeps every thread busy, and POA 0.7.0. A `.ytp` made with `-mfsb` or `-mpoa` needs this version or later.

### `v0.9.9ah`

Published 2026-12-25 from commit `75173d3`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ah), [Changelog](Changelog).

Errors that say what happened, and patterns that skip nothing silently; same `.ytp` format.

### `v0.9.9ag`

Published 2026-12-25 from commit `5b9fac3`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ag), [Changelog](Changelog).

For installers: `ytool info`, progress in bytes and a clean cancel; same `.ytp` format.

### `v0.9.9af`

Published 2026-12-25 from commit `7a2ef83`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9af), [Changelog](Changelog).

Fixes `.ytp` files that could not be decoded with zstd data, and folders on `Z:` under Wine; same `.ytp` format.

### `v0.9.9ae`

Published 2026-12-24 from commit `08cfcfb`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ae), [Changelog](Changelog).

OSREP 1.0.0 inside; the `.ytp` files are the same as 0.9.9ad's.

### `v0.9.9ad`

Published 2026-12-24 from commit `a1bfecc`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ad), [Changelog](Changelog).

Fixes a data loss with `-osrep:m1`, `-osrep:m2` and `dup` and 2 GiB or more (affected: 0.9.9c to 0.9.9ac).

### `v0.9.9ac`

Published 2026-12-24 from commit `db08318`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ac), [Changelog](Changelog).

Built with FPC 3.2.4. Same behaviour and same `.ytp` format as 0.9.9ab.

### `v0.9.9ab`

Published 2026-12-23 from commit `95a4a9b`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9ab), [Changelog](Changelog).

Fixes `execute`: with several threads, `decode` could write a different file and still report success. It also
finds programs in `PATH`. Same `.ytp` format as 0.9.9aa.

### `v0.9.9aa`

Published 2026-12-23 from commit `e319ba6`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9aa), [Changelog](Changelog).

`-mpoa` is faster when threads are free, `-mpja` takes less memory (PJA 0.9.22), and the codec libraries are
updated. Same `.ytp` format as 0.9.9z. (After `z` come `aa`, `ab`...)

### `v0.9.9z`

Published 2026-12-23 from commit `2cd6bbb`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9z), [Changelog](Changelog).

Fixes streams left out when several Oodle codecs are used together (`-mmermaid+selkie`, or `-mhydra` with
any other). Same `.ytp` format as 0.9.9y.

### `v0.9.9y`

Published 2026-12-22 from commit `49c5000`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9y), [Changelog](Changelog).

`-mpoa` makes whole `.flac` files smaller, through POA 0.6.0. A `.ytp` made with `-mpoa` needs this
version or later; any other stays as it was.

### `v0.9.9x`

Published 2026-12-22 from commit `b0390e4`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9x), [Changelog](Changelog).

Fixes for damaged `.ytp` files and for pipes, links and devices as output; `-mlzma` much faster on mixed
data; OSREP 0.1.0. Same `.ytp` format as 0.9.9w.

### `v0.9.9w`

Published 2026-12-22:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9w), [Changelog](Changelog).

Fixes `-mpja` with big photos on Windows (0.9.9u and 0.9.9v, full `ytool.exe`: please update), and
`-mfsb` takes about half the time. Same `.ytp` format as 0.9.9v.

### `v0.9.9v`

Published 2026-12-21:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9v), [Changelog](Changelog).

`-mpmpa` (MP3, MP2 and MP1, through PMPA 0.9.1) and Oodle's own library on Linux x64. Same `.ytp`
format; a `.ytp` made with `-mpmpa` needs this version or later.

### `v0.9.9u`

Published 2026-12-21 from commit `8d82086`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9u), [Changelog](Changelog).

zpaq-std 2.25.0 (lz6's new names: `-zsp:ma:lz6hc` is hc v2, the old one is `lz6hc1`), PPA 0.9.2
(interlaced PNG and 16-bit RGB smaller) and PJA 0.9.19 (less memory). Same `.ytp` format both ways
with 0.9.9t.

### `v0.9.9t`

Published 2026-12-20 from commit `ebd7640`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9t), [Changelog](Changelog).

Plugins: `.so` library plugins on Linux, `ytool plugin-test`, a plugin kit in `contrib/plugin-sdk`
([Writing plugins](Writing-plugins)), and warnings instead of silent failures. Same `.ytp` format both
ways with 0.9.9s.

### `v0.9.9s`

Published 2026-12-20 from commit `6806c00`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9s), [Changelog](Changelog).

`-mppa` recompresses PNG, APNG, MNG and JNG through PPA 0.9.1; `analyze` recommends three measured and
checked combinations (fast, balanced, max); POA 0.3.0 makes `-mfsb` about twice as fast; zpaq-std 2.24.0,
fast-lzma2 1.2.1. Files from 0.9.9a-r decode, and 0.9.9r decodes 0.9.9s files except PNG taken with
`-mppa`.

### `v0.9.9r`

Published 2026-12-19 from commit `04e4d1e`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9r), [Changelog](Changelog).

`-mfsb` recompresses FMOD sound banks (FSB5, Vorbis) through POA 0.2.1; zpaq-std 2.23.0 (`-zsp:ma:lz6hc2`)
and PJA 0.9.18. Files from 0.9.9a-q decode, and 0.9.9q decodes 0.9.9r files except banks taken with
`-mfsb`.

### `v0.9.9q`

Published 2026-12-12 from commit `c5083b0`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9q), [Changelog](Changelog).

New versions of its parts: zpaq-std 2.22.3 (`-zsp` fits its threads in the free memory, also when
decoding), OSREP 0.0.23 (`-osrep:b<N>` is MB) and PJA 0.9.16. Files from 0.9.9a-p decode, and 0.9.9p
decodes 0.9.9q files.

### `v0.9.9p`

Published 2026-12-11 from commit `de169fc`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9p), [Changelog](Changelog).

Fixes from a code review and from testillo (an lz4 stream with a patch did not decode; `find`, `erase`
and `replace` ended with 0 on missing files), and `-zsp` lowers zpaq-std's threads to what fits in the
free memory. Files from 0.9.9a-o decode, and 0.9.9o decodes 0.9.9p files.

### `v0.9.9o`

Published 2026-12-10 from commit `efaf163`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9o), [Changelog](Changelog).

With srep 4.02's library, file names go to srep as they are, in any script. Files from 0.9.9a-n decode,
and 0.9.9n decodes 0.9.9o files.

### `v0.9.9n`

Published 2026-12-10 from commit `11d3bdd`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9n), [Changelog](Changelog).

`analyze` on folders (and samples that find Unity bundles), names with accents or any script on Windows
(srep too), and `-nocolor`. Files from 0.9.9a-m decode, and 0.9.9m decodes 0.9.9n files.

### `v0.9.9m`

Published 2026-12-10 from commit `06cf7f0`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9m), [Changelog](Changelog).

`-munity` (Unity bundles), lz4 1.10.0's fast mode and 1.7.5's lz4hc after 1.11.1 for `-mlz4`/`-mlz4hc`,
and a progress bar for srep, OSREP and zpaq-std (2.22.1). Files from 0.9.9a-l decode; a file that used
the older lz4 does not decode with 0.9.9l.

### `v0.9.9l`

Published 2026-12-10 from commit `e49be3f`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9l), [Changelog](Changelog).

OSREP 0.0.22 (was 0.0.20) and zpaq-std 2.22.0 for `-zsp` (was 2.21.0), both with the same bytes as
before. Files from 0.9.9a-k decode, and 0.9.9k decodes 0.9.9l files.

### `v0.9.9k`

Published 2026-12-09 from commit `bd6dd2f`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9k), [Changelog](Changelog).

Ctrl+C (and SIGTERM, and Cancel in ytool-gui) stops a run cleanly: the programs it started stop,
its temporary files and the unfinished output are deleted, exit code 130. Temporary files go next to
the output, and the next run deletes those a killed run left. Empty folders are stored. Fixes from a
test of folders: `-d1` decoded to wrong bytes (0.9.9j), a file that ends early made the `.ytp` grow
without end, decode over larger files kept their tail, link loops, `\` in Linux names, names
Windows cannot write. Files from 0.9.9a-j decode; 0.9.9j decodes 0.9.9k files without empty folders.

### `v0.9.9j`

Published 2026-12-05 from commit `4e9b516`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9j), [Changelog](Changelog).

`-srep[:m#:...]`/`-osrep[:m#:...]` (one option for the deduplicator and its parameters; the older
`-dd#`/`-ddo` with `-sp`/`-osp` still work), preflate several times faster on large streams,
OSREP 0.0.20. Fixes: the decode access violation under heavy load, `-e` on Linux, a failing final
compressor is an error, preflate with `-zsp`, the same `.ytp` with any `-t`, 32-bit `-zsp` memory,
srep blocks above 8 MB. Files from 0.9.9a-i decode.

### `v0.9.9i`

Published 2026-12-05 from commit `88cdac6`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9i), [Changelog](Changelog).

Folders: `decode` makes the output folder, a one-file `.ytp` keeps its name, `?` in patterns, the
output left out of a pattern, and progress for folders. Progress names the step that runs (precomp,
srep/OSREP, final compressor). An unquoted pattern no longer writes over a file; xor/rc4/aes with
`-r` fixed. Files from 0.9.9a-h decode.

### `v0.9.9h`

Published 2026-12-04 from commit `316fe8d`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9h), [Changelog](Changelog).

ytool-gui redone (black theme with a coral accent, Ubuntu Mono, a control for every `precomp`
option), `-zsp:ma:<algorithm>[:<level>]`, zpaq-std 2.21.0, and stricter `-l`, `-m` and `-sp`
checks. Files from 0.9.9a-g decode.

### `v0.9.9g`

Published 2026-12-03 from commit `7d6ecbb`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9g), [Changelog](Changelog).

Every codec inside ytool: the full packages need no library next to the program (srep excepted,
never shipped). LZO is now plzo (MIT), so no GPL code ships. New `-zsp#` (zpaq-std), `-chunk` and
ytool-gui. Two variants of each package: full and `-plugins`. Files from 0.9.9a-f decode.

### `v0.9.9f`

Published 2026-11-27 from commit `21d0660`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9f), [Changelog](Changelog).

zlib, lz4, libdeflate, lzlib and OSREP built into ytool; no system codec library on Linux (LZO, FLAC
and WavPack pinned and shipped); safer folder decoding. Files from 0.9.9a-e decode.

### `v0.9.9e`

Published 2026-11-27 from commit `423285e`:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9e), [Changelog](Changelog).

The command line says what is wrong (unknown commands, missing files, misplaced or unknown
options), and 84 reference `.ytp` files from the published 0.9.9a–d are decoded by every build.

### `v0.9.9d`

Published 2026-11-27 from commit `6573ef2`: damaged `.ytp` files always fail with a message (found
by fuzzing the decoder). [Release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9d). Four packages as in 0.9.9c (Linux x64/x86, Windows x64/x86, Windows 7 or later) with
`libdeflate` 1.26, `lzlib` 1.16 and **OSREP 0.0.18**. Not included: srep (program or library,
`libsrep.so`/`srep.dll`, from [srep-builds](https://github.com/YadeWira/srep-builds) 3.98; the
library is used first) and Oodle. Files from 0.9.9b and 0.9.9c decode.

### `v0.9.9c`

Published 2026-11-27 from commit `92b0cf1`: `-mlibdeflate`, `-mlzip`, `analyze` rewritten, OSREP
0.0.18 shipped, srep as a library. [Release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9c).

Checked before publishing: the strict regression suite on Linux x64 (602 of 602) and the suite on
Linux x86 (601 of 601), the libsrep check (the program's bytes, used before a failing program),
every codec's `.ytp` across arches, and on real Windows 10 and Windows 7, x64 and x86,
`tests/smoke-windows.cmd` (23 of 23), `-ddo`, `analyze`, and srep as program and as library.

### Previous: `v0.9.9b`

Published 2026-11-26 from commit `797d081` (the binaries were built from `aa32bd3`; the commit
after it changes only a test and a release script). What it brings:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9b) and the
[Changelog](Changelog).

- **`ytool-linux-x64.tar.gz`** and, new, **`ytool-linux-x86.tar.gz`**: `ytool` and the codec
  libraries it loads (`libpja.so`, `libbrunsli.so`, `libpreflate.so`, `liblz4.so` 1.11.1,
  `libzstd.so` 1.6.0, `libfast-lzma2.so`). zlib (needed to start), LZO, FLAC and WavPack come
  from the system; on x86 they must be the 32-bit ones (`lib32z1` on a 64-bit Debian/Ubuntu).
- **`ytool-windows-x64.zip`** and **`ytool-windows-x86.zip`**: `ytool.exe` and every codec
  DLL (zlib 1.4, LZO, PJA, brunsli, preflate, lz4, zstd, FLAC, WavPack, fast-lzma2). Windows
  7 or later. The DLLs import only system DLLs (checked by `contrib/package-release.sh`).
- **Not included**: srep (`-dd1`..`-dd5`; builds at
  [srep-builds](https://github.com/YadeWira/srep-builds)), OSREP (`-ddo`, preview; releases at
  [omega-srep](https://github.com/YadeWira/omega-srep/releases)) and Oodle (proprietary).

**Files**: 0.9.9b writes `XTP2` (literal data checked) and reads 0.9.9a's `XTP1`. One
exception: a 0.9.9a `.ytp` made on x86 holding an lz4 fast-mode stream (x86 lz4 now writes
the 64-bit bytes). Files from `v0.9.7`/`v0.9.8` are not promised to decode. See
[Precomp File Format](Precomp-File-Format).

How it was checked before publishing: the full regression suite in strict mode on Linux x64
(508/508, every codec required to process streams) and on Linux x86 (507/507, every codec
processing streams); every codec's `.ytp` decoding across arches (x64 → x86 and x86 → x64);
a smoke test of each extracted Linux package comparing each codec's output with a literal
store; and `tests/smoke-windows.cmd` on real Windows 10 and Windows 7, x64 and x86: 21 of 21
on each, with the same cross-arch decode on Windows 10.

### Previous: `v0.9.9a`

Published 2026-11-26 from commit `7553e02`, the first release measured against xtool 0.9.9:
[release notes](https://github.com/YadeWira/ytool/releases/tag/v0.9.9a). Its one documented
exception, an lz4 fast-mode frame from a 64-bit lz4 not reproduced on x86, is fixed in 0.9.9b.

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
