# Build System Internals

This page explains *why* each build script does what it does — for the commands
themselves, see [Installation and Building](Installation-and-Building).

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

Builds the **external** `.so` files (and `srep64`) that sit loose in the repo root
next to the `ytool` binary — distinct from the two scripts above, which produce
objects linked *into* the binary. Every plugin build is independent and best-effort:
one failing doesn't stop the rest. Builds, from real upstream sources cloned into
`contrib/.csrc/`: `srep` ([Intensity/srep](https://github.com/Intensity/srep)),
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

Cross-compiles the same plugin set to `.dll` via mingw-w64 + cmake, plus `srep.exe`.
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

### srep Windows port

The most involved piece of this script, quoted in full:

> "La API de threading de srep (Compression/LZMA2/C/ThreadsUnix.h) es la misma del
> LZMA SDK de 7-Zip (Igor Pavlov, dominio publico); el lado Windows (ThreadsWin32.\*)
> no venia en este fork (se quedo solo con el Unix), asi que se agrega adaptado desde
> el LZMA SDK oficial (contrib/srep-win32/). Handle.h es un stub: Synchronization.h lo
> incluye bajo #ifdef _WIN32 pero ninguna clase de ese archivo usa un tipo "Handle".
> Ademas: -DUNICODE/-D_UNICODE (Common.h asume TCHAR=wchar_t), -lole32 -luuid (COM, por
> el indicador de progreso del taskbar de Windows 7, feature irrelevante para un helper
> headless pero que igual hay que linkear), y un shim de mayuscula/minuscula para
> <ShObjIdl.h> (mingw-w64 trae "shobjidl.h"; solo importa en un FS case-sensitive como
> Linux, en Windows real nunca fue un problema)."

Concretely: `srep`'s upstream Intensity fork only ever kept the Unix half of its
threading backend. Rather than write new threading logic, `contrib/srep-win32/ThreadsWin32.{h,c}`
adapt the equivalent, public-domain Win32 implementation from the LZMA SDK itself
(same function signatures srep already expected: `Thread_Create`/`Wait`/`Close`,
`ManualResetEvent_*`/`AutoResetEvent_*`, `Semaphore_*`, `CriticalSection_*`).
`contrib/srep-win32/Handle.h` is an empty stub — a *different*, unrelated missing
header that `Synchronization.h` includes under `#ifdef _WIN32`, but confirmed (by
reading every class in that file) to be genuinely unused, not load-bearing.
`contrib/mingw-shims/ShObjIdl.h` is a one-line `#include <shobjidl.h>` redirect,
needed only because mingw-w64 ships that header lowercase and Linux's filesystem is
case-sensitive (irrelevant on real Windows). `-lole32 -luuid` link the COM interfaces
srep's (unused, for this headless use case) Windows-7-taskbar-progress-indicator
feature needs.

Verified end-to-end: `srep.exe` runs a real external-dedup round-trip
(`precomp -dd1`) bit-exact on Windows, and produces a nearly byte-identical `.pmp`
compared to the same test file run through `srep64` on Linux (186791 vs 186737 bytes,
same 60/90 duplicate streams found) — confirming it's genuinely the same algorithm on
both platforms, not a divergent reimplementation.

## `winbuild.ps1`

The native (non-cross-compiled) Windows build, run **on** a Windows machine with
FPC/Lazarus 3.2.2 via PowerShell 7:

```powershell
& $fpc -Mdelphi -Sg -O2 -FU.fpcout -Fucompat -Fucommon -Fuprecompressor -Fuio `
  -Fuimports -Fusources -Fucontrib\mORMot -Fucontrib\LZ4Delphi -Fucontrib\ZSTD4Delphi `
  -Fucontrib\XXHASH4Delphi -Fucontrib\ParseExpression -oytool.exe ytool.dpr
```

Same flags as the Linux build (backslash paths). Includes a defensive fix for an
observed FPC-on-Windows quirk: FPC sometimes drops the `.exe` extension from `-o`,
leaving a binary literally named `ytool` (no extension) instead of `ytool.exe` — the
script checks for this and renames it if needed.
