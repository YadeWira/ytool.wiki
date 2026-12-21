# Codec Plugin / Dynamic Loading System

Most codecs don't link against their backing library at compile time — they load it
dynamically at startup, so a missing library degrades gracefully to "codec
unavailable" instead of a hard crash or link failure.

## `TLibImport`

`common/LibImport.pas`'s `TLibImport` class wraps FPC's `dynlibs` unit
(`TLibHandle`/`LoadLibrary`), providing a uniform `LoadLib`/`GetProcAddr`/`Loaded`
interface across Windows and Unix. Every `imports/*.pas` unit follows the same
skeleton: a module-level `Lib: TLibImport`, an `Init` procedure that tries to load the
library and resolve its function pointers, and `initialization`/`finalization`
sections that call `Init`/`Deinit`. A `DLLLoaded: Boolean` flag (checked before any
codec attempts to use the library) is only set once every function pointer the codec
actually needs resolved successfully.

## Load order

The exact fallback chain varies slightly per codec but follows this general pattern
(`imports/ZLibDLL.pas`'s `Init` as the concrete example):

1. **User-specified path** — a CLI flag like `-zlib<path>`, tried first.
2. **Bundled name** — `PluginsPath + 'zlib1.dll'` (or the codec's equivalent), a file
   expected to sit next to the `ytool` binary.
3. **System library** (Unix only) — e.g. `libz.so.1` by soname, via the OS's normal
   dynamic-linker search path.

At each step, the codec doesn't just check `Lib.Loaded` — it also verifies that a
known symbol actually resolves (`zlibVersion` for zlib) before considering that step
successful, since a file loading doesn't guarantee it's the right library.

Some codecs go further: zlib's `Init` inspects `zlibCompileFlags()` to detect whether
the loaded build uses `stdcall` (a Windows-API-flavored zlib build) or `cdecl`
(POSIX-flavored), and binds a different set of function pointers accordingly — the
same *Pascal* code has to work against either ABI depending on what library it finds
at runtime.

## The `DLLLoaded` gate

Codec units check `DLLLoaded` before registering themselves as available at all — see
`PrecompMain.pas`'s `CodecAvailable[...]` checks, gated on each `imports/*.pas` unit's
`DLLLoaded`. If a library never loads, the codec simply never appears as usable via
`-m`; there's no error dialog or startup failure, `ytool` just runs with fewer codecs.

## Oodle as the dormant-by-design case study

Oodle (`imports/OodleDLL.pas`) is the clearest example of graceful degradation by
design, not by accident — no Oodle library ships with `ytool` at all (proprietary, no
legal redistribution), so it is *expected* to stay dormant on a fresh install.

The `0.9.6`-recreated `-oodl#` multi-library loader (see
[Changelog](Changelog#0906)) tries every candidate in order — each `-oodle<path>` the
user passed, then default filenames `oo2core_9` down to `oo2core_3`, then
`oo2ext_9` down to `oo2ext_3` — and accepts the **first one that both loads and
resolves `Oodle_CheckVersion`**, rather than the pre-`0.9.6` behavior of trying only
one candidate without validating it was actually a real Oodle library:

```pascal
// 0.9.6 (-oodl#): se prueban varias librerias oodle EN ORDEN; gana la primera que carga
// Y resuelve Oodle_CheckVersion. ...
```

If you legally have an `oo2core`/`oo2ext` DLL/`.so` (e.g. extracted from a game you
own), drop it next to the binary under one of the default names, or point
`-oodle<path>` at it directly, and the codec activates immediately with no rebuild
required.

## Gotcha: FPU exception masking (PJA)

FPC unmasks FPU exceptions by default (unlike a typical C runtime, which masks them).
packJPG's DCT math and packMP3's IMDCT math both assumed the C-runtime-masked mode —
without a fix, a completely normal floating-point operation inside either library
raised `SIGFPE` and crashed the whole process the moment that codec ran. Both are gone
since 0.9.9a; PJA, which replaced packJPG, makes the same assumption in its C core. The
fix is one line, applied right after the library successfully loads
(`imports/PJADLL.pas`; it was also in the deleted `imports/PackMP3DLL.pas`):

```pascal
if DLLLoaded then
  SetExceptionMask([exInvalidOp, exDenormalized, exZeroDivide, exOverflow,
    exUnderflow, exPrecision]);
```

This is the single most important gotcha for anyone wiring a new floating-point-heavy
C/C++ library into `ytool` — see
[Build System Internals](Build-System-Internals) for where else this pattern applies.

## Removing a codec: the slot stays

Every stream header stores positions, not names: which module in the `Codecs` array
(`TStreamHeader.Codec`) and, in the stream's option bits, which of that module's
methods. Taking
an entry out would renumber everything after it, so an old `.ytp` would hand its streams
to the wrong codec. Removed codecs therefore keep their place:

- **A method inside a module** keeps an empty entry in that module's name list:
  `PrecompMedia` keeps slot 1 (`packjpg`) empty (3, `jojpeg`'s, is `ppa` since 0.9.9s, and 4,
  `packmp3`'s, is `pmpa` since 0.9.9v), and
  `PrecompZLib` keeps slot 1 (`reflate`).
- **A whole module** is replaced by `precompressor/PrecompReserved.pas`, a module that
  does nothing: no names, so no `-m` method reaches it, and `Init` returns `False`, so
  nothing scans with it. It holds the place of `PrecompPackPNG`, removed in 0.9.9a.

A removed method's name is then an unknown method (`Method '...' not found`, exit 1).
