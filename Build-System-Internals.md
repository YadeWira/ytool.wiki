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
stayed on `v5.0d` after the script moved to `v5.0f`. And three scripts shared
`contrib/.csrc/lz4` with different pins — the Windows ones asked for `v1.9.4`, the Linux
one for nothing — so whichever ran first decided the version: the `liblz4.dll` published
in v0.9.8 was built from 1.10.0 while its script said 1.9.4.

Seven dependencies had no pin at all and are now fixed to the commit each was actually
built from: xxHash, preflate, fast-lzma2, brunsli, packMP2, flac and WavPack. Prefer a SHA
to a tag — a tag can move.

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
| every Windows import is a DLL Windows ships | a `-posix` `packjpg_dll.dll` imported `libwinpthread-1.dll`; `LoadLibrary` failed with 126 and the codec was silently off |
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
does not survive redirection, so that step stays manual, comparing `.pmp` sizes in the VM.

## `build-native-linux.sh`

Rebuilds the lz4/zstd/lzma native C objects that get **linked directly into** the
`ytool` binary (not loaded as `.so` files) — output
`contrib/{LZ4Delphi,ZSTD4Delphi,LZMADelphi}/*.linux.x64.o`. Clones zstd v1.5.2 (must
match `ZSTD_VERSION_STRING` in `ZSTDLib.pas` — a version mismatch would compile but
could misbehave subtly) and a recent lz4 release into `contrib/.csrc/` (gitignored).

For lzma (`PrecompLZMA.pas`, `-mlzma` — a new codec, not inherited from the original
Delphi project), the script downloads the official LZMA SDK (Igor Pavlov, public
domain) from 7-zip.org and extracts it with `7z`/`7za` (needs p7zip installed — the
SDK only ships as a `.7z` archive). **Pinned to 19.00**, not the current release:
from 20.xx onward `LzmaEnc.c` references `MatchFinderMt_*` symbols unconditionally
(needing `LzFindMt.c`/`Threads.c` even in a single-threaded build), while 19.00 still
guards them behind `#ifndef _7ZIP_ST`, matching this codec's single-threaded build.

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

Cross-compiles the xxHash and lzma native objects for Windows, via
`x86_64-w64-mingw32-gcc`. Why not zstd/lz4 too:

> "Por que solo xxHash: el repo trae prebuilt los objetos Windows de zstd
> (zstd4delphi.\*.x64.o) y lz4 (LZ4DELPHI.\*.X64.OBJ) heredados del proyecto Delphi
> original, pero NO traia el de xxHash (xxhashlib lo esperaba pero nunca existio)."

The zstd/lz4 Windows objects are prebuilt artifacts inherited from the original Delphi
project; only xxHash was ever missing, so only it needs rebuilding — from the exact
same C source used on Linux. Output: `XXHASH4Delphi/XXHASH4DELPHI.{SSE2,AVX2}.X64.O`.
Undefined CRT symbols this object leaves dangling (`malloc`/`free`/`memcpy`/etc.)
resolve later from Pascal `public name` exports in `xxhashlib.pas`; `___chkstk_ms`
resolves from a prebuilt stub, `contrib/LIBC/chkstk_ms.x64.o`.

lzma (`-mlzma`) has no prebuilt Windows object at all — it's new, not inherited — so
this script cross-compiles `LZMADelphi/lzmadelphi.win64.x64.o` from the same
`_7ZIP_ST` amalgamation used on Linux. One Windows-only wrinkle: `Alloc.c` compiles
`BigAlloc`/`MidAlloc` (dead code here — nothing calls them, only the malloc-based
`g_Alloc` is ever used) unconditionally under `#ifdef _WIN32`, and their
`VirtualAlloc`/`VirtualFree` calls pull in a kernel32 import FPC's
`{$L}`-linked-object model can't resolve at final link time (`undefined
__imp_VirtualAlloc`/`__imp_VirtualFree`). Fixed in `lzmadelphi.c` by redefining
`VirtualAlloc`/`VirtualFree` as macros to `malloc`/`free` — defined *after* its own
`#include <windows.h>` so the real prototypes are already parsed and don't get
clobbered — rather than patching the vendored SDK file itself.

## `build-plugins-linux.sh`

Builds the **external** `.so` files (and `osrep64`) that sit loose in the repo root
next to the `ytool` binary — distinct from the two scripts above, which produce
objects linked *into* the binary. Every plugin build is independent and best-effort:
one failing doesn't stop the rest. Builds, from real upstream sources cloned into
`contrib/.csrc/`: `liblz4.so` (lz4 pinned to commit `0774d05`, see
[Installation and Building](Installation-and-Building) for why Linux ships its own),
`srep` ([omega-srep](https://github.com/YadeWira/omega-srep), pinned to tag `v1.0.5` —
was [Intensity/srep](https://github.com/Intensity/srep), see below),
`packjpg` (`libpackjpg.so`, fork [YadeWira/packJPG](https://github.com/YadeWira/packJPG)),
`preflate` (`libpreflate.so`), `fast-lzma2` (`libfast-lzma2.so`), `brunsli`
(`libbrunsli.so`, needs cmake + vendored brotli static libs), `packmp3`
(`libpackmp3.so`, patched with `sed` to force C-linkage since upstream only exports
that for `BUILD_DLL`/Windows builds).

The documented cross-cutting lesson:

> "LECCION FPC<->C: las libs con punto flotante intensivo (packjpg DCT, etc.) pueden
> disparar SIGFPE bajo FPC (que desenmascara las excepciones FPU). El fix vive en el
> lado Pascal (SetExceptionMask en el \*DLL.pas correspondiente), no aqui."

See [Codec Plugin System](Codec-Plugin-System#gotcha-fpu-exception-masking-packjpg--packmp3)
for the actual fix.

## `build-plugins-windows.sh`

Cross-compiles the same plugin set to `.dll` via mingw-w64 + cmake, plus `osrep.exe`.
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

**packMP3-specific trap**: its `pmplib_*` function *bodies* (not just their export
attribute) live inside `#if defined(BUILD_LIB)` in the `.cpp` file itself — without
`-DBUILD_LIB`, the functions don't compile in at all, silently, with zero warnings.
`-DBUILD_DLL` alone doesn't fix this either: that branch of the header gives
`__declspec(dllexport)` *without* `extern "C"`, causing C++ name-mangled exports
instead. `-DBUILD_LIB` is the flag that both compiles the function bodies in and picks
the header's `extern "C"` branch.

**`jojpeg_dll.dll` is never built** on either platform — no public source exists for
it (same situation as Oodle, see [Codec Reference](Codec-Reference#oodle)).

### srep Windows port — superseded, and the dependency is moving back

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
for the full investigation). omega-srep already ships its own Win32 threading backend
and correctly gates the LZMA-SDK `Handle.h` stub out for MinGW builds
(`Synchronization.h`'s `#if defined(_WIN32) && !defined(__MINGW32__) && ...`), so
`contrib/srep-win32/` was deleted. The only shim that
still applies is `contrib/mingw-shims/ShObjIdl.h` (a one-line `#include <shobjidl.h>`
redirect, needed because mingw-w64 ships that header lowercase and Linux's filesystem
is case-sensitive — irrelevant on real Windows, and unrelated to either srep fork).
`-DUNICODE`/`-D_UNICODE` and `-lole32 -luuid -lshell32 -ladvapi32` (COM, for the
Windows 7 taskbar progress indicator — unused for this headless case but still linked)
are still needed, now sourced from omega-srep's own Makefile rather than hand-derived.

> **Pending: moving back to `Intensity/srep`.** The decision has been taken to return
> to upstream, which is still the reference implementation. Nothing has landed yet, so
> the tree still pins omega-srep v1.0.5. Three things must come back with it, all
> recoverable from git history:
>
> 1. **The two inline-asm patches** — `"rm"`→`"qm"` plus a `"cc"` clobber in
>    `Compression/SREP/hashes.cpp`, and the VMAC `ADD128`/`PMUL64` strict-aliasing fix
>    in `Compression/_Encryption/hashes/vmac/vmac.c` (via `contrib/patch_srep_vmac.py`).
>    Both were deleted in `300a5ab`; neither ever existed upstream, so a fresh clone
>    has them unfixed.
> 2. **`contrib/srep-win32/`** (3 files, from `054c42e`) — upstream has no Win32
>    threading backend at all.
> 3. **The `-d` flag on the decode invocation** in `PrecompMain.pas`, per the table
>    above.
>
> The Windows COM/`-DUNICODE` link flags documented below were hand-derived *for*
> Intensity/srep, so they apply again as-is once the port returns.

**Breaking change**: omega-srep's on-disk format is a deliberate clean break from
upstream (`.osr` extension, `OSRP` magic bytes instead of `SREP`) — any `.pmp` made
with `-dd1` before this migration can no longer be decoded.

**The two CLIs are *not* identical**, contrary to what this page used to claim. Measured
against the actual 2014 `Intensity/srep` binary (`48f4b97`) while auditing the pending
move back to it:

| Operation | omega-srep | Intensity/srep |
|---|---|---|
| encode | `-m<N> - -` (stdin → stdout) | identical, works |
| decode | `-m<N>f <in> <out>` | **`-d -m<N>f <in> <out>`** — the `-d` mode flag is mandatory |
| decode with `-` as *input* | works | fails: `ERROR! Not found SREP compressed file footer in file -` |

Without `-d`, Intensity/srep sees two filenames and defaults to *compression*: it
re-compresses the already-compressed file and exits 0, producing output 100.04% the
size of its input with no error at all. ytool's actual decode call is file → stdout
(`<tmpfile> -`), which that binary does support, so the only code change a switch needs
is inserting the `-d`.

Verified end-to-end: an initial 6/6 cross-arch round-trip gate passed before
migrating, but a later, more targeted repro (duplicate patterns derived from zlib
streams, `-m1f`) found the win32 build still rejecting valid win64-encoded output
with its own internal checksum-mismatch error — isolated entirely outside ytool
and root-caused to a GCC strict-aliasing miscompile in VMAC's 32-bit fallback,
fixed upstream in omega-srep. The full cross-architecture regression matrix
(357/357) now passes with zero `-dd1` failures. See
[Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
for the complete investigation and fix.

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
  auto-decorated — verified the same way). The remaining two/seven are real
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
`build-plugins-windows-x86.sh` now build it from source (zlib 1.3.1,
`win32/zlib.def` for the export list — the directory is named "win32" in
zlib's own upstream tree regardless of target bitness, works unchanged for
both) and it's confirmed a drop-in replacement: verified bit-exact round-trip
on both architectures before replacing the release asset.

### The remaining 8 plugin codecs for i686 — all built, one cross-arch gap found

`build-plugins-windows-x86.sh` now covers everything `build-plugins-windows.sh`
does: srep, lzo2, packjpg, preflate, fast-lzma2, packmp3, FLAC, WavPack,
brunsli — same recipes, just the i686 cross-compiler, built in parallel and
verified individually. Only one genuinely 32-bit-specific bug surfaced, and
one behavioral gap that isn't really a 32-bit bug either:

- **srep** (`Compression/SREP/hashes.cpp`, `Intensity/srep` at the time) had an
  inline-asm CRC32 helper with a `"rm"` (register-or-memory) constraint on a
  `uint8` operand — valid on x86_64 (every GPR has a REX byte-addressable
  form) but not on i386, where only eax/ebx/ecx/edx have legacy 8-bit
  sub-registers; GCC's i386 codegen failed with "unsupported size for integer
  register" (reported at the enclosing function due to inlining). Fixed at
  the time by narrowing the constraint to `"qm"` (byte-addressable registers
  only) via an idempotent `sed` patch in the build script. **Historical
  note**: this whole dependency was later migrated to
  [omega-srep](https://github.com/YadeWira/omega-srep) — see "srep Windows
  port — superseded by the omega-srep migration" above — after a separate,
  never-resolved cross-architecture bug turned out to be unfixable in this
  frozen upstream. The `"qm"` fix (and everything else in this bullet) no
  longer applies to the current build.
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
