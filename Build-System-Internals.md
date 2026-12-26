# Build System Internals

This page explains *why* each build script does what it does — for the commands
themselves, see [Installation and Building](Installation-and-Building).

## Pinned dependencies: `contrib/pin-repo.sh`

Every build script sources this helper and fetches each dependency with
`pin_repo <url> <dir> <ref>`. It compares the checkout's `HEAD` with the requested
revision, corrects the checkout when they differ, syncs submodules if the repo declares
any, and **fails** when the result is still not the requested revision.

It replaced `[ -d "$dir" ] || git clone --depth 1 --branch <ver>`, which looks like a pin
and is not one: when the directory already exists the clone is skipped, so the ref only
ever applies to a fresh checkout. Two consequences actually shipped. `contrib/.csrc/packJPG`
stayed on `v5.0d` after the script moved to `v5.0f` (packJPG was later replaced by PJA,
in 0.9.9a). And three scripts shared
`contrib/.csrc/lz4` with different pins — the Windows ones asked for `v1.9.4`, the Linux
one for nothing — so whichever ran first decided the version: the `liblz4.dll` published
in v0.9.8 was built from 1.10.0 while its script said 1.9.4.

Seven dependencies had no pin at all and are now fixed to the commit each was actually
built from: xxHash, preflate, fast-lzma2, brunsli, packMP2, flac and WavPack (packMP2, a
build dependency of packMP3, left the scripts with it in 0.9.9a). Prefer a SHA to a tag —
a tag can move.

## Packaging: `contrib/package-release.sh`

```bash
contrib/package-release.sh <outdir> [--win-bin <dir-with-ytool.exe-and-ytool-x86.exe>]
```

Builds Linux, then refuses to produce any archive unless every gate passes. Each gate
corresponds to a defect that reached a published release:

| Gate | What shipped without it |
|---|---|
| each artifact newer than the newest source | `winbuild.ps1` exited 0 on a failed compile and left last week's `.exe` in place |
| regression suite in **strict** mode | a codec that does nothing passes every round-trip |
| engagement measured on the *extracted* archive, against the literal-store size | same, one level up: the package, not the tree |
| every Windows import is a DLL Windows ships | a `-posix` `packjpg_dll.dll` (no longer shipped since 0.9.9a) imported `libwinpthread-1.dll`; `LoadLibrary` failed with 126 and the codec was silently off |
| explicit file manifest | `liblz4.dll` was never packaged; three codecs dead on Windows from the start |
| single-level nesting | zips shipped as `ytool-windows-x64/ytool-windows-x64/` |
| README version claims match the binaries | the README credited omega-srep `v1.0.1` against a binary reporting `1.0.5` |

Two of those checks were broken when first written, which is the argument for testing a
check before trusting it. `objdump` translates its headers, so under a Spanish locale
`DLL Name:` never matched and the import scan passed having read nothing; it runs under
`LC_ALL=C` now, and an unreadable import table is a failure, not a warning. The version
probe ran `osrep64`, which with no arguments waits on stdin and hung the run; it reads the
binary's strings instead. The import gate was verified in both directions: it accepts the
shipped `liblz4.dll` and rejects a deliberately `-posix`-built DLL, naming
`libwinpthread-1.dll`, `libgcc_s_seh-1.dll` and `libstdc++-6.dll`.

Windows engagement is the one thing it cannot check: `ytool`'s status output on Windows
does not survive redirection, so that step stays manual, comparing `.ytp` sizes in the VM.

## `build-native-linux.sh`

Rebuilds the lz4/zstd/lzma native C objects that get **linked directly into** the
`ytool` binary (not loaded as `.so` files) — output
`contrib/{LZ4Delphi,ZSTD4Delphi,LZMADelphi}/*.linux.x64.o`. Clones zstd v1.5.2 (must
match `ZSTD_VERSION_STRING` in `ZSTDLib.pas` — a version mismatch would compile but
could misbehave subtly) and a recent lz4 release into `contrib/.csrc/` (gitignored).

For lzma (`PrecompLZMA.pas`, `-mlzma` — a new codec, not inherited from the original
Delphi project), the script sources `contrib/fetch-lzma-sdk.sh`, which fetches the LZMA
SDK (Igor Pavlov, public domain) **26.06** (since 0.9.9a; was 19.00) and extracts it with
`7z`/`7za` (needs p7zip installed — the SDK only ships as a `.7z` archive). It is pinned
the way `pin-repo.sh` pins a git checkout: one directory per version
(`contrib/.csrc/lzma-sdk-26.06`), the archive checked against its SHA-256, and the
version read back from `7zVersion.h`. The old check was `[ -d lzma-sdk-ref ]`, so an
existing directory kept whatever version was extracted into it first.

The SDK used to be held at 19.00 because from 20.xx `LzmaEnc.c` referenced the
multithreaded match finder even in a single-threaded build. That no longer applies:
`lzmadelphi.c` defines `Z7_ST` (the SDK 21+ spelling of `_7ZIP_ST`), which keeps
`LzFindMt.c`/`Threads.c` out, and includes `LzFindOpt.c`. See
[Codec Reference](Codec-Reference#raw-lzma1--mlzma) for what changed in the output.

The key gotcha, verbatim from the script's own comments:

> `zstd: -DZSTD_DISABLE_ASM (evita los .S de huf_decompress; usa fallback C, salida
> identica). NO se incluye xxhash.c: zstd deja XXH64 sin definir y se resuelve al
> enlace final desde el objeto de lz4 (que SI incluye xxhash.c). Asi se evita el choque
> de simbolos XXH* al enlazar lz4lib + ZSTDLib juntos.`
> `lz4: incluye xxhash.c -> es el "dueno" de los simbolos XXH* (usados tambien por la
> unidad xxhashlib).`

In short: **lz4's object is the sole owner of every `XXH*` symbol**. zstd's object is
deliberately built *without* its own xxhash, leaving `XXH64` etc. undefined — those
references resolve at the final link step from lz4's object instead. Building zstd
with its own xxhash.c included would cause duplicate-symbol link errors when both
objects get linked into the same binary.

## `build-native-windows.sh`

Cross-compiles the xxHash, zstd, lz4 and lzma native objects for Windows, via
`x86_64-w64-mingw32-gcc` (`build-native-windows-x86.sh` does the same with the i686
compiler).

Since 0.9.9a the zstd and lz4 objects (`ZSTD4Delphi/zstd4delphi.{sse2,avx2}.x64.o`,
`LZ4Delphi/lz4delphi.{sse2,avx2}.x64.obj`, and the `.x86` ones) are rebuilt here from
pinned sources: zstd v1.5.2 for these internal objects and lz4 1.11.1. Before, the repo
carried binaries inherited from the Delphi project (zstd 1.5.2, lz4 1.9.3, no stated
origin), and this script built only xxHash, which the Delphi project never shipped. These
objects serve only internal uses (the cache, helpers); `-mzstd` and `-mlz4*` load
`libzstd`/`liblz4` instead. Both names of each pair get the same object: the AVX2 one is
only linked with `-dAVX2`, which no build here sets.

xxHash is built from the same pinned source as on Linux (v0.8.4). Output:
`XXHASH4Delphi/XXHASH4DELPHI.{SSE2,AVX2}.X64.O`. Undefined CRT symbols this object leaves
dangling (`malloc`/`free`/`memcpy`/etc.) resolve later from Pascal `public name` exports
in `xxhashlib.pas`; `___chkstk_ms` resolves from a prebuilt stub,
`contrib/LIBC/chkstk_ms.x64.o`.

lzma (`-mlzma`) is cross-compiled to `LZMADelphi/lzmadelphi.win64.x64.o` from the same
amalgamation used on Linux. Windows-only wrinkles, all handled in `lzmadelphi.c` rather
than by patching the vendored SDK:

- `Alloc.c` compiles `BigAlloc`/`MidAlloc` (dead code here — only the malloc-based
  `g_Alloc` is used) under `#ifdef _WIN32`, and their `VirtualAlloc`/`VirtualFree` calls
  pull in a kernel32 import FPC's `{$L}`-linked-object model can't resolve at final link
  time (`undefined __imp_VirtualAlloc`/`__imp_VirtualFree`). Redefined as macros to
  `malloc`/`free`, *after* `lzmadelphi.c`'s own `#include <windows.h>` so the real
  prototypes are already parsed.
- Since 26.06, `Alloc.c`'s `SetLargePageSize` calls `GetModuleHandle`/`GetProcAddress`;
  both are macro-redirected the same way.
- `CpuArch.c` is left out: it imports `GetModuleHandleA`/`GetProcAddress`/
  `IsProcessorFeaturePresent`. `CPU_IsSupported_SSE41`/`AVX2`/`NEON` are stubbed to
  False, which keeps the scalar normalization path in `LzFind.c`; the amalgamation gives
  the same bytes as the real SDK 26.06 in 213 of 213 cases.
- On x86, `WinLibcShim` gained `_realloc`, which the newer SDK needs.

## `build-plugins-linux.sh`

Builds the **external** `.so` files that sit loose in the repo root
next to the `ytool` binary — distinct from the two scripts above, which produce
objects linked *into* the binary. Every plugin build is independent and best-effort:
one failing doesn't stop the rest. Builds, from real upstream sources cloned into
`contrib/.csrc/`: `liblz4.so` (lz4 1.11.1, see
[Installation and Building](Installation-and-Building) for why Linux ships its own),
`libzstd.so` (zstd 1.6.0, own checkout `contrib/.csrc/zstd-lib`),
`pja` (`libpja.so`: PJA 0.9.23's released library, downloaded rather than built and
checked against the release's SHA-256, renamed from the release's `pja.so`),
`preflate` (`libpreflate.so`), `fast-lzma2` (`libfast-lzma2.so`, 1.2.0 from YadeWira/ultra-fast-lzma2), `brunsli`
(`libbrunsli.so`, needs cmake + vendored brotli static libs). Since 0.9.9a it no longer
builds `libpackmp3.so` (with its packMP2 dependency) or downloads `libpackpng.so`: both
codecs were removed. Their successors PPA (0.9.9s) and PMPA (0.9.9v) are downloaded as
released libraries, SHA-256 checked (`pin-repo.sh`: `fetch_ppa`, `fetch_pmpa`).

The documented cross-cutting lesson:

> "LECCION FPC<->C: las libs con punto flotante intensivo (packjpg DCT, etc.) pueden
> disparar SIGFPE bajo FPC (que desenmascara las excepciones FPU). El fix vive en el
> lado Pascal (SetExceptionMask en el \*DLL.pas correspondiente), no aqui."

See [Codec Plugin System](Codec-Plugin-System#gotcha-fpu-exception-masking-pja)
for the actual fix.

## `build-plugins-windows.sh`

Cross-compiles the same plugin set to `.dll` via mingw-w64 + cmake. srep is no longer
built here (see [srep-builds](https://github.com/YadeWira/srep-builds)). PJA is not
built either: `pja.dll` (`pja-x86.dll` from the x86 script) is PJA 0.9.23's released
DLL, downloaded and checked against the release's SHA-256. It imports only
`kernel32`, `oleaut32` and `user32`.
Sibling of the Linux plugin script — same upstream sources, different toolchain.

A blanket workaround used across most of these builds:

> "LECCION MinGW: los headers upstream (packjpg/packmp3/fast-lzma2) definen su macro
> EXPORT/API con `__declspec(dllexport)` solo bajo ciertos -D (BUILD_DLL, BUILD_LIB,
> FL2_DLL_EXPORT...); para no depender de que cada uno este bien cableado, TODOS los
> links de plugin agregan `-Wl,--export-all-symbols`"

`-Wl,--export-all-symbols` forces the PE export table regardless of whether the
upstream source's own export macro is correctly wired for a given `-D` combination —
a blunt but reliable fix, used everywhere except `fast-lzma2`, which already has its
own working `-DFL2_DLL_EXPORT=1` macro.

**packMP3-specific trap** (history: packMP3 was removed in 0.9.9a, and
`packmp3_dll.dll` is no longer built): its `pmplib_*` function *bodies* (not just their export
attribute) live inside `#if defined(BUILD_LIB)` in the `.cpp` file itself — without
`-DBUILD_LIB`, the functions don't compile in at all, silently, with zero warnings.
`-DBUILD_DLL` alone doesn't fix this either: that branch of the header gives
`__declspec(dllexport)` *without* `extern "C"`, causing C++ name-mangled exports
instead. `-DBUILD_LIB` is the flag that both compiles the function bodies in and picks
the header's `extern "C"` branch.

`jojpeg` and `reflate` were removed in 0.9.9a: no source exists for `jojpeg_dll`, and
reflate's `RAW2HIF_DLL`/`HIF2RAW_DLL` are closed (see
[Codec Reference](Codec-Reference#closed--unavailable-codecs)). `packmp3_dll.dll` and the
downloaded `packpng.dll` left in the same release, with their codecs.

### srep Windows port — superseded twice, now back on upstream

This section used to document a from-scratch Win32 threading port ytool had to add
for `Intensity/srep` (its upstream fork only ever kept the Unix half of its threading
backend — `contrib/srep-win32/ThreadsWin32.{h,c}`, adapted from the public-domain LZMA
SDK, plus an empty `contrib/srep-win32/Handle.h` stub for an unrelated missing header).

That port was removed when ytool migrated the `-dd<N>` dependency from `Intensity/srep`
to [omega-srep](https://github.com/YadeWira/omega-srep) after a real cross-architecture
bug in the frozen upstream (a win64-encoded `-dd1` stream failed its own checksum
decoded on the win32 build; 4 candidate causes were ruled out before the real one
was found and fixed — see
[Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
for the full investigation). While omega-srep was pinned it shipped its own Win32
threading backend, so `contrib/srep-win32/` was deleted then; it is restored now that
the tree is back on upstream. The only other shim is `contrib/mingw-shims/ShObjIdl.h`
(a one-line `#include <shobjidl.h>` redirect, needed because mingw-w64 ships that
header lowercase and Linux's filesystem is case-sensitive — irrelevant on real
Windows, and unrelated to either srep fork).
`-DUNICODE`/`-D_UNICODE` and `-lole32 -luuid -lshell32 -ladvapi32` (COM, for the
Windows 7 taskbar progress indicator — unused for this headless case but still linked)
are still needed. They were hand-derived for Intensity/srep in the first place, so
they apply unchanged now.

> **Done: `Intensity/srep` is back.** Upstream, frozen since 2014 (`48f4b97`), is the reference
> implementation again and omega-srep is out of the tree. What it took, all measured:
>
> 1. **The encode method, not the decode flag, was the blocker.** The bare `-m<N>` form writes an
>    index-LZ footer that the decoder reaches by *seeking* to end-of-file. `DecChunk` feeds srep
>    through its stdin pipe, and a pipe cannot seek, so every `-dd1` decode died with
>    `ERROR! Not found SREP compressed file footer in file -` (exit 4). Encoding with `-m<N>f`
>    (future-LZ) keeps the footer inside the stream: only `-m1f`/`-m1o` decode from a pipe, while
>    `-m0`/`-m1`/`-m2`/`-m3` all fail. Future-LZ also produces a slightly smaller stream
>    (123,592 vs 123,620 bytes for a 360 KB input — no duplicated index) at the cost of a scratch
>    file, since it re-reads its input: stdin compression writes `srep-data.tmp` into the working
>    directory (`-temp=` relocates it).
> 2. **Both inline-asm patches came back** — `"rm"`→`"qm"` plus a `"cc"` clobber in
>    `Compression/SREP/hashes.cpp`, and the VMAC `ADD128`/`PMUL64` strict-aliasing fix in
>    `vmac.c` via `contrib/patch_srep_vmac.py`. Neither ever existed upstream, so a plain clone
>    has them unfixed. On i386 the CRC32 one is not a miscompile but a hard failure: only
>    eax/ebx/ecx/edx have 8-bit sub-registers there.
> 3. **`contrib/srep-win32/` is back** (3 files, from `054c42e`) — upstream has no Win32
>    threading backend at all, so it is copied into the clone before each Windows build.
>
> The Windows COM/`-DUNICODE` link flags documented below were hand-derived *for* Intensity/srep,
> so they apply again as-is, which is why this section still describes them.

Verified end-to-end: an initial 6/6 cross-arch round-trip gate passed before
migrating, but a later, more targeted repro (duplicate patterns derived from zlib
streams, `-m1f`) found the win32 build still rejecting valid win64-encoded output
with its own internal checksum-mismatch error — isolated entirely outside ytool
and root-caused to a GCC strict-aliasing miscompile in VMAC's 32-bit fallback,
fixed upstream in omega-srep. The full cross-architecture regression matrix
(357/357) now passes with zero `-dd1` failures. See
[Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
for the complete investigation and fix.

## `winbuild-wine.sh`

Since 0.9.9ac the released Windows programs are built on Linux: FPC 3.2.4's own `fpc.exe` runs under Wine and
builds x64 and x86 at once, the GUI's LCL from its sources. It stops if PJA's C objects are not of the commit
whose units are compiled. The commands are in [Installation and Building](Installation-and-Building).

## `winbuild.ps1`

The native (non-cross-compiled) Windows build, run **on** a Windows machine with
FPC/Lazarus 3.2.2 via PowerShell 7:

```powershell
& $fpc -Mdelphi -Sg -O2 -FU.fpcout -Fucompat -Fucommon -Fuprecompressor -Fuio `
  -Fuimports -Fusources -Fucontrib\mORMot -Fucontrib\LZ4Delphi -Fucontrib\ZSTD4Delphi `
  -Fucontrib\XXHASH4Delphi -Fucontrib\ParseExpression -Fucontrib\LZMADelphi `
  -oytool.exe ytool.dpr
```

Same flags as the Linux build (backslash paths), including `-Fucontrib\LZMADelphi` —
`PrecompLZMA.pas` needs `LZMALib`, and omitting that path fails with
`Fatal: Can't find unit LZMALib used by PrecompLZMA`. (The README and this page both
used to omit it; the `.ps1` scripts always had it, so only the documentation was
wrong.) Includes a defensive fix for an
observed FPC-on-Windows quirk: FPC sometimes drops the `.exe` extension from `-o`,
leaving a binary literally named `ytool` (no extension) instead of `ytool.exe` — the
script checks for this and renames it if needed.

## i386-win32 (32-bit Windows)

`contrib/build-native-windows-x86.sh` / `contrib/build-plugins-windows-x86.sh` /
`contrib/winbuild-x86.ps1` are the 32-bit siblings of the scripts above. Building
i386-win32 requires a **separate, standalone** native FPC 3.2.2 distribution
targeting i386-win32 (`fpc-3.2.2.i386-win32.exe` from SourceForge) installed at its
own path (e.g. `C:\fpc-win32`), independent of the win64 Lazarus install — there is
no official `x86_64-win64.cross.i386-win32` cross package for this FPC version, but
none is needed either: a Windows 7/10/11 x64 host runs 32-bit binaries natively via
WOW64, so a native i386-win32 compiler running under WOW64 is sufficient.

Getting the full `ytool.dpr` to actually link for i386-win32 surfaced several bugs
that had nothing to do with 32-bit specifically — they were just never exercised
before, since win32 had never linked. All confirmed with small isolated test
programs before touching the real bindings:

- **FPC always adds a leading underscore to `cdecl` externals on i386-win32**,
  whether or not you specify an explicit `name` clause — Delphi does not do this
  (it uses the literal name). Two of the inherited win32 bindings had *already*
  added their own leading underscore (assuming Delphi's literal-name behavior),
  so FPC's auto-decoration doubled it up into an undefined, double-underscored
  symbol:
  - `contrib/LZ4Delphi/lz4lib.pas`'s `_PU = '_'` constant on WIN32 (Chet-generated,
    meant to emulate C name mangling manually) — fixed to `_PU = ''`.
  - `contrib/ZSTD4Delphi/ZSTDLib.pas` and `contrib/XXHASH4Delphi/xxhashlib.pas`'s
    "private" underscore-prefixed identifiers (`_ZSTD_compress`, `_XXH32`, etc.,
    ~120 declarations total) with no `name` clause — fixed by adding
    `external name 'NoUnderscoreName'` explicitly everywhere it was missing.
  - A handful of these were *also* missing the `cdecl;` keyword entirely
    (`_ZSTD_loadDEntropy`, `_HUF_readStats_wksp`) — without it, FPC doesn't apply
    the auto-underscore at all, so these needed the opposite fix (adding `cdecl;`).
  - Separate, unrelated bug found in the same file: `_ZSTD_COMPRESSBOUND` was bound
    against `'ZSTD_COMPRESSBOUND'`, which is a C *macro* in zstd.h and was never a
    real linker symbol — the real function is `ZSTD_compressBound` (lowercase c).
- **FPC does NOT auto-decorate `stdcall` externals at all** (no underscore, no
  `@N` suffix) — the opposite problem from cdecl. `contrib/LZMADelphi/LZMALib.pas`'s
  `LzmaUncompress` (the LZMA SDK's own `stdcall` function, decorated
  `_LzmaUncompress@24` in the compiled object) needs the fully decorated name
  spelled out explicitly: `external name '_LzmaUncompress@24'`.
- **FPC's i386-win32 RTL doesn't provide `memset`/`memcpy`/`memmove`/`malloc`/
  `calloc`/`free`**, nor GCC's 64-bit arithmetic helpers (`__udivdi3` and
  siblings — i386 has no native 64-bit divide/shift instructions) nor its
  stack-probe helper (`__alloca`/`___chkstk`, needed for large stack frames) —
  all referenced internally by the statically-linked zstd/xxhash/lz4 C objects.
  New unit `contrib/WinLibcShim/WinLibcShim.pas` supplies the first six as plain
  Pascal wrappers around `Move`/`FillChar`/`GetMem`/`FreeMem`, exported via
  `public name '_realname'` (unlike `external`, `public name` is **not**
  auto-decorated — verified the same way). `_realloc` was added in 0.9.9a for the
  LZMA SDK 26.06 object. The remaining two/seven are real
  objects `build-native-windows-x86.sh` extracts straight out of the local
  `i686-w64-mingw32-gcc` toolchain's own `libgcc.a` (`ar x`) — not reimplementable
  in Pascal, since they're raw ASM manipulating `ESP`/register-passed operands
  directly, not normal calling-convention functions.
- mORMot's `SynCrypto.pas` wants `contrib/mORMot/static/i386-win32/sha512-x86.o`
  for its `SHA512_X86` path — the only source available,
  `contrib/mORMot/sha512-x86.obj`, is a legacy Delphi-era OMF object FPC's linker
  rejects outright (`Illegal COFF Magic`), and isn't a real GNU COFF object at
  all. Sidestepped by building with `-dABSOLUTEPASCAL` (already in
  `winbuild-x86.ps1`), which routes `SynCrypto.pas` to its pure-Pascal SHA512
  fallback instead of the `SHA512_X86` path — no object file needed. (An earlier
  attempt to confirm this seemed to fail because of **stale `.ppu` files** left
  over in `contrib/mORMot/` from a previous build attempt with different flags —
  FPC skipped recompiling `SynCrypto.pas` and kept hitting the old error until
  those were deleted.)

Verified via WOW64 on the existing Win7 SP1 x64 test VM: genuine PE32 (not
PE32+), and a bit-exact round-trip (encode with the shipped 64-bit `ytool.exe`,
decode with the new 32-bit one) across zlib, `-mlz4f`, `-mlzma`, and `-mpackpng`
(SHA256-identical to the original in every case).

### `zlib1.dll`: from source now, both architectures

`zlib1.dll` is a hard load-time dependency (not `LoadLibrary`-loaded like the
plugin codec DLLs — the process won't even start without it, `STATUS_DLL_NOT_FOUND`)
because mORMot's `SynCrypto.pas`/`SynZip.pas` link against an external zlib on
Win64 (its own `USEEXTZLIB` conditional-compilation block). The DLL previously
shipped was of undocumented origin — its size didn't match either mingw-w64
host copy (`/usr/x86_64-w64-mingw32/lib/zlib1.dll` or the UCRT variant), and no
build script anywhere referenced it. Both `build-plugins-windows.sh` and
`build-plugins-windows-x86.sh` now build it from source (zlib 1.4 since 2026-11-25, 1.3.1 before;
deflate output identical in 3888 of 3888 cases measured,
`win32/zlib.def` for the export list — the directory is named "win32" in
zlib's own upstream tree regardless of target bitness, works unchanged for
both) and it's confirmed a drop-in replacement: verified bit-exact round-trip
on both architectures before replacing the release asset.

### The remaining 8 plugin codecs for i686 — all built, one cross-arch gap found

`build-plugins-windows-x86.sh` now covers everything `build-plugins-windows.sh`
did at the time: srep, lzo2, packjpg, preflate, fast-lzma2, packmp3, FLAC, WavPack,
brunsli (srep and packjpg have since left both scripts; PJA's `pja-x86.dll` is
downloaded, not built) — same recipes, just the i686 cross-compiler, built in parallel and
verified individually. Only one genuinely 32-bit-specific bug surfaced, and
one behavioral gap that isn't really a 32-bit bug either:

- **srep** (`Compression/SREP/hashes.cpp`, `Intensity/srep` at the time) had an
  inline-asm CRC32 helper with a `"rm"` (register-or-memory) constraint on a
  `uint8` operand — valid on x86_64 (every GPR has a REX byte-addressable
  form) but not on i386, where only eax/ebx/ecx/edx have legacy 8-bit
  sub-registers; GCC's i386 codegen failed with "unsupported size for integer
  register" (reported at the enclosing function due to inlining). Fixed by
  narrowing the constraint to `"qm"` (byte-addressable registers only) plus a
  defensive `"cc"` clobber, via an idempotent `sed` patch in every build script.
  **Still applies** — the tree is back on this upstream, see "srep Windows port"
  above. It is not merely a codegen fix on i386: with `"rm"` the 32-bit build
  does not compile at all.
- **FLAC**: built with `-DWITH_ASM=OFF` (disables libFLAC's legacy
  hand-written i386 asm, untested by upstream in years against a modern mingw
  toolchain) as a safety default -- this was never the real problem, though.
  **FIXED**: the 32-bit `libFLAC_dynamic-x86.dll` never actually loaded in a
  real 32-bit process (`LoadLibrary` failed with `ERROR_MOD_NOT_FOUND`)
  because it depended on `libgcc_s_dw2-1.dll`, a MinGW i686 dwarf2-unwind
  runtime DLL that ships with the mingw-w64 toolchain but isn't part of any
  stock Windows install (win64 builds use SEH instead and never had this
  dependency, which is why only the 32-bit side was affected). Since
  `FLACDLL.DLLLoaded` came back `False`, `FlacEncode` was never even called --
  ytool's own "codec didn't improve this stream" fallback
  (`PrecompMedia.pas:1036`) silently stored every stream literally, which
  looked reversible in same-architecture testing (160,114 bytes vs. a genuine
  ~147,000 bytes -- ~8% -- on 64-bit) and only surfaced as a hard decode
  failure when asked to decode a stream from the working 64-bit encoder. Fix:
  added `-DCMAKE_SHARED_LINKER_FLAGS="-static-libgcc"` to the FLAC CMake
  invocation in `contrib/build-plugins-windows-x86.sh`, statically linking
  the GCC runtime instead of depending on the external DLL -- every other
  plugin in that script already had this flag on its own gcc/g++ command
  line, FLAC's CMake path was just the one that got missed. Verified: the new
  DLL only imports `KERNEL32`/`msvcrt`, loads in a real 32-bit process, and
  both same-arch and the original cross-arch case now round-trip bit-exact
  with genuine compression. See
  [Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
  for the full story.
- Every other plugin (lzo2, packjpg, preflate, fast-lzma2, packmp3, WavPack,
  brunsli) compiled clean on the first attempt with the verbatim win64 recipe,
  no source changes needed — verified with `file` (genuine PE32/Intel i386,
  not PE32+) and a real bit-exact cross-architecture round-trip (64-bit
  encode, 32-bit decode) for each.

A prebuilt `ytool-windows-x86.zip` (all of the above, `ytool.exe` + every
plugin DLL) is now on the [Releases page](Releases-and-Downloads).
