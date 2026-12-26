# Installation and Building

Prebuilt binaries are on the [Releases page](https://github.com/YadeWira/ytool/releases)
(see [Releases & Downloads](Releases-and-Downloads)). This page covers building from
source, including *why* each build step exists — for the raw copy-paste commands with
no explanation, the [README](https://github.com/YadeWira/ytool/blob/fpc-migration/README.md)
is faster to skim.

## Prerequisites

**Linux**: FPC 3.2.4 (3.2.2 also works), a C compiler (`clang++` or `g++`), `git`, `cmake` (for brunsli),
`7z`/`7za` (p7zip, to extract the LZMA SDK), `curl` and `unzip` (for the downloaded
PJA library).

**Windows**: two phases, with two different toolchains —
1. Cross-compile the native objects and plugin libraries **from Linux** using
   `x86_64-w64-mingw32-gcc`/`g++` and `cmake`.
2. Compile the actual `ytool.exe` with FPC's native Windows compiler: **on Linux under
   Wine** (`contrib/winbuild-wine.sh`, how the releases are built since 0.9.9ac) or **on
   Windows** (`contrib/winbuild.ps1`, `winbuild-x86.ps1`).

## Linux build

```bash
# 1. native objects (lz4/zstd/xxhash/lzma), linked INTO the binary
bash contrib/build-native-linux.sh

# 2. optional plugins (lz4, zstd, pja, preflate, fast-lzma2, brunsli)
#    as .so files, loaded at runtime next to the binary
bash contrib/build-plugins-linux.sh

# 3. the ytool binary itself
mkdir -p .fpcout          # -FU.fpcout does not create it; FPC fails without it
fpc -Mdelphi -Sg -O2 -FU.fpcout -Fucompat -Fucommon -Fuprecompressor -Fuio \
  -Fuimports -Fusources -Fucontrib/mORMot -Fucontrib/LZ4Delphi -Fucontrib/ZSTD4Delphi \
  -Fucontrib/XXHASH4Delphi -Fucontrib/ParseExpression -Fucontrib/LZMADelphi \
  -oytool ytool.dpr
```

Step 1 and step 3 are both required for a working binary at all; step 2 is optional —
without it, `ytool` still works with every codec that has a system-library fallback
(see below) or is built into the binary, but the plugin-only codecs (PJA, brunsli,
preflate, fast-lzma2 final-stage) stay unavailable. (External dedup,
`-dd<N>`, needs an `srep64`/`srep.exe` you supply; no build script produces it.) Step 2
also builds `liblz4.so`; without it the lz4 codecs fall back to the distro's
`liblz4.so.1`, which works but ties `.ytp` portability to whichever lz4 version each
machine has installed (see the note under the table below).

Two things that are easy to miss on a fresh clone, both measured:

- **Step 1 cannot be skipped** even though the repo already contains `.obj`/`.o` files
  for Windows. The four Linux objects (`lz4delphi.linux.x64.o`,
  `xxhash4delphi.linux.x64.o`, `zstd4delphi.linux.x64.o`, `lzmadelphi.linux.x64.o`) are
  *generated* and matched by the `*.o` ignore rule, so they are not in a clone. Skipping
  step 1 fails at link time with `ld.bfd: no se puede encontrar lz4delphi.linux.x64.o`
  and three more like it — after a successful 5-second compile, which makes it look like
  a source problem rather than a missing artifact.
- **`-FU.fpcout` needs the directory to exist.** FPC does not create its own output
  directory; without `mkdir -p .fpcout` the compile dies on the first unit with
  `Can't create object file: .fpcout/IOUtils.o (error code: 2)`.

Verified end to end: a clean `git clone` of the current tree, then those two steps, then
step 3, produces a binary **byte-identical** (sha256 `9c23720e…`) to a build from the
long-lived working tree — which is also how the mORMot trimming was proven harmless.

`pja` (`libpja.so`/`pja.dll`) is the one plugin **not** built from source by these
scripts. Its library is PJA 0.9.23's released `libpja` binary, downloaded from the GitHub
release and checked against the release's SHA-256 (the Linux script renames the
release's `pja.so` to `libpja.so`). packPNG, which was fetched the same way, was removed
in 0.9.9a along with packMP3; their successors are PPA (0.9.9s) and PMPA (0.9.9v)
(see [Codec Reference](Codec-Reference)).

## Windows build

```bash
# on Linux: cross-compile everything Windows-side needs
bash contrib/build-native-windows.sh    # native lz4/zstd/xxhash/lzma objects (mingw-w64)
bash contrib/build-plugins-windows.sh   # plugin DLLs (mingw-w64 + cmake)
# then copy the source tree + the produced .dll/.exe files to a Windows machine
```
```powershell
# on Windows, with FPC/Lazarus 3.2.2 installed:
pwsh -File contrib\winbuild.ps1
```

`winbuild.ps1` runs the same FPC flags as the Linux build (adjusted for `\` paths) and
defensively renames the output if FPC drops the `.exe` extension from `-o` (a real,
observed FPC-on-Windows quirk — see
[Build System Internals](Build-System-Internals#winbuildps1)).

### The six Windows programs from Linux, under Wine

```bash
# once: FPC 3.2.4 for Windows (both compilers) in a Wine prefix; Wine needs a display (Xvfb does)
wine fpc-3.2.4.win32.and.win64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- '/DIR=C:\fpc324'
# LCL: the Lazarus sources, for ytool-gui.exe
WINEPREFIX=<prefix> LCL=<lazarus sources> bash contrib/winbuild-wine.sh <outdir>
```

It writes `ytool.exe`, `ytool-plugins.exe` and `ytool-gui.exe`, and their `-x86` versions. Building is not
testing: run them on real Windows.

## Windows x86 (32-bit) build

Same idea, i686 sibling scripts, plus a separate FPC install:

```bash
# on Linux:
bash contrib/build-native-windows-x86.sh    # native lz4/zstd/xxhash/lzma objects + WinLibcShim helpers (i686 mingw-w64)
bash contrib/build-plugins-windows-x86.sh   # plugin DLLs, -x86 suffix (i686 mingw-w64 + cmake)
# then copy the source tree + the produced -x86.dll/.exe files (renamed, see the
# script's own final message) to a Windows machine
```
```powershell
# on Windows: requires a SEPARATE, standalone native i386-win32 FPC 3.2.2
# (fpc-3.2.2.i386-win32.exe from SourceForge), installed at its own path,
# independent of the win64 Lazarus install -- there's no official win64->win32
# cross package for this FPC version, but none is needed either: any 64-bit
# Windows runs 32-bit binaries natively via WOW64.
pwsh -File contrib\winbuild-x86.ps1
```

See [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)
for the FPC-specific bugs this build surfaced along the way (all fixed, none
actually 32-bit-specific in cause) and the one known remaining limitation
(`-mflac` doesn't actually compress on this build, see
[Known Issues & Limitations](Known-Issues-and-Limitations#-mflac-on-32-bit-windows-the-encoder-silently-never-runs-not-just-a-cross-arch-decode-bug)).

## Runtime library resolution

Several codecs load their backing library dynamically at startup via `TLibImport`
(FPC's `dynlibs`, see [Codec Plugin System](Codec-Plugin-System)). Load order is:
1. a user-specified path (e.g. `-zlib<path>`, `-zstd<path>`, `-lz4<path>`,
   `-oodle<path>`),
2. a bundled file next to the binary (the Windows `.dll` name),
3. **on Linux only**, a system library by soname.

| Codec | Bundled name (Windows) | System fallback (Linux) |
|---|---|---|
| zlib | `zlibwapi.dll` | `libz.so.1` |
| Zstandard | `libzstd.dll` (1.6.0, shipped) | `libzstd.so` **shipped next to the binary**, then `libzstd.so.1` |
| LZ4 | `liblz4.dll` | `liblz4.so` **shipped next to the binary**, then `liblz4.so.1` |
| LZO | `lzo2.dll` | `liblzo2.so.2` |
| FLAC | `libFLAC_dynamic.dll` | `libFLAC.so` (system, no plugin build needed on Linux) |
| WavPack | `wavpackdll.dll` | `libwavpack.so.1` (system, no plugin build needed on Linux) |

An earlier version of this page said zstd and LZ4 were **built into the binary** and that
the table above only applied when you passed `-zstd<path>`/`-lz4<path>` on purpose. That
was wrong. Native lz4, zstd and xxhash objects *are* linked in (step 1 of the build), but
only the internal prefetch cache uses them. **Every codec that reconstructs zstd or lz4
streams loads the library dynamically**, through `imports/ZSTDDLL.pas` and
`imports/LZ4DLL.pas`, every run — verified with `strace`.

That distinction has consequences, because those codecs are sensitive to the library
version: lz4 1.9.4 and 1.10.0 emit different bytes at the same level (`LZ4HC_CLEVEL_MIN`
moved from 3 to 2), so a `.ytp` encoded against one can fail — or come back the same
length with different bytes — when restored against the other. For that reason the Linux
build now ships its own `liblz4.so` and loads it ahead of the system copy; the soname
remains only as a last resort for a bare binary. `-lz4` and `-zstd` are repeatable: each
occurrence adds a candidate, tried in order before the bundled and system libraries.

Plugin-only codecs (PJA, brunsli, preflate, fast-lzma2) have **no
system-library fallback at all** on either platform — they only work if step 2's build
script produced the matching `.so`/`.dll` next to the binary. External dedup (`-dd<N>`)
likewise needs an `srep64`/`srep.exe` next to the binary, which this repository does not
provide. Oodle never has a
bundled or system fallback; see [Codec Reference](Codec-Reference#oodle) for why.

## Verifying your build

```bash
tests/regression.sh              # rebuilds + runs the full corpus, must print 0 FAIL
NO_BUILD=1 tests/regression.sh   # skip the rebuild, test the binary that's already there
```

See [Testing & Regression Suite](Testing-and-Regression-Suite) for exactly what's
covered and how many round-trips run.

## Troubleshooting

- **"no existe el fichero o el directorio" for `.so`/`.dll` files, or a codec silently
  reports unavailable**: run the matching `build-plugins-*.sh` script — most codecs
  beyond zlib/zstd/lz4/lzo/FLAC/WavPack need it (see the table above).
- **`SIGFPE`/crash inside a media codec (pja)**: this is a known FPC↔C
  interop gotcha (FPC unmasks FPU exceptions that a library's floating-point code
  assumes stay masked) — already handled in `imports/PJADLL.pas` via
  `SetExceptionMask(...)` right after the library loads. If you see this, you're likely
  running against a stale/manually-built library that skipped that fix — rebuild via
  the provided scripts rather than compiling the upstream source directly.
- **Building srep for Windows yourself** (no script here builds it any more; see
  [srep-builds](https://github.com/YadeWira/srep-builds)): link errors mentioning
  `__imp_Co*` (COM) need `-lole32 -luuid`, and `#error "You must define OS!"` needs
  `-DFREEARC_WIN`.
- **FPC drops `.exe` from `-o` on Windows**: cosmetic, `winbuild.ps1` already renames
  the output; harmless if you're driving FPC yourself, just rename manually.
