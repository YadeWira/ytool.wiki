# Architecture Overview

## Directory map

| Directory | Contents | Purpose |
|---|---|---|
| `common/` | `DStorage.pas`, `LibImport.pas`, `Threading.pas`, `Utils.pas` | Cross-cutting infrastructure used everywhere: `LibImport.pas` is the dynamic-library loader every `imports/*.pas` unit builds on (see [Codec Plugin System](Codec-Plugin-System)); `Threading.pas` wraps `TThread`/`TTask` since FPC 3.2.2 lacks Delphi's anonymous methods/closures; `Utils.pas` is a grab-bag of stream classes and helpers imported almost everywhere; `DStorage.pas` is DirectStorage/D3D12 bindings, Windows+Delphi-only, an empty stub elsewhere. |
| `compat/` | `IOUtils.pas`, `Diagnostics.pas`, `TimeSpan.pas` | Small hand-written shims reproducing just the slice of the Delphi RTL/VCL that ytool needs but FPC doesn't ship (`TPath`/`TDirectory`, `TStopwatch`, `TTimeSpan`). |
| `precompressor/` | `PrecompMain.pas` + 14 more units | The precompression engine. `PrecompMain.pas` is the orchestrator (CLI parsing, encode/decode drivers, dedup, progress display); one unit per codec family (`PrecompZLib`, `PrecompLZ4`, `PrecompLZO`, `PrecompZSTD`, `PrecompMedia`, `PrecompOodle`, `PrecompCrypto`, `PrecompINI`/`PrecompINIEx`, `PrecompSearch`, `PrecompDLL`, `PrecompEXE`, `PrecompDStorage`); `PrecompUtils.pas` holds shared types (`TPrecompressor`, stream-info records, `TDatabase`). |
| `imports/` | 14 units, one per codec's backing library | Thin Pascal bindings that dynamically load third-party libraries (zlib, lz4, lzo, brunsli, packjpg, packmp3, wavpack, FLAC, preflate, reflate, fast-lzma2, Oodle) via `common/LibImport.pas`. |
| `io/` | `IOCommon.pas` + 5 more | The legacy binary-patching subsystems (`find`/`erase`/`replace`/`execute`/`decode`-`extract`) — see [Legacy Toolkit](Legacy-Toolkit). |
| `dbgenerator/` | `DbgMain.pas`, `DbgUtils.pas` | The `generate` subcommand. |
| `sources/` | `lz4.pas` | A single vendored pure-Pascal LZ4 port (BSD-2-Clause). |
| `contrib/` | vendored libraries + all build tooling | mORMot subset, `LZ4Delphi`/`ZSTD4Delphi`/`XXHASH4Delphi`, `ParseExpression`, `FastMM4-AVX`, `Delphi_MemoryModule`, `grittibanzli`, vendored preflate C++ sources, `LIBC/` (prebuilt Windows CRT stub objects), `mingw-shims/` and `srep-win32/` (Windows-porting shims — see [Build System Internals](Build-System-Internals)), every `build-*.sh`/`winbuild.ps1` script, and the gitignored `.csrc/` source cache. |
| `tests/` | `regression.sh`, `gen_corpus.py`, `lzo_gen.c` | See [Testing & Regression Suite](Testing-and-Regression-Suite). |

Also at the repo root: `testdata/` (real sample files by format, gitignored) and
`test-files2.tar` (a large gitignored real-world corpus used only when `FULL=1`).

## `ytool.dpr`: entry point & dispatch

The `uses` clause pulls in roughly 35 units: `cthreads` first (the Unix pthreads
driver, must precede any `TThread`/`TTask` usage), an optional `FastMM4` (disabled by
default — see [Licensing & Third-Party Attribution](Licensing-and-Third-Party-Attribution)),
the four `common/` units, vendored `contrib/` libraries, all 14 `imports/*.pas` codec
bindings, `sources/lz4`, all 15 `precompressor/*.pas` units, both `dbgenerator/*.pas`
units, and all 6 `io/*.pas` units.

The 8 real subcommands are dispatched via a simple string-prefix chain:

```pascal
if ParamStr(1).StartsWith(CommandPrecomp, True) then ...
else if ParamStr(1).StartsWith(CommandGenerate, True) then ...
else if ParamStr(1).StartsWith(CommandFind, True) then ...
// ... erase, replace, extract, execute, decode
```

`decode` is the one exception — it doesn't run a fixed decoder, it reads a magic dword
from the input and picks one at runtime. See
[Precomp File Format](Precomp-File-Format) for the exact dispatch table.

## The `TPrecompressor` pattern

Every codec plugs into `PrecompMain` through one shared record type
(`precompressor/PrecompUtils.pas`):

```pascal
TPrecompressor = record
  Names: TArray<String>;
  Initialised: Boolean;
  Init: _PrecompInit;
  Free: _PrecompFree;
  Parse: _PrecompParse;
  Scan1: _PrecompScan1;
  Scan2: _PrecompScan2;
  Process: _PrecompProcess;
  Restore: _PrecompRestore;
end;
```

Each codec unit declares a single module-level `var Codec: TPrecompressor;` and
populates its function pointers in that unit's own `initialization` section — e.g.
`PrecompZLib.pas`:

```pascal
initialization
Codec.Names := [];
...
Codec.Init := @ZlibInit;
Codec.Free := @ZlibFree;
Codec.Parse := @ZlibParse;
Codec.Scan1 := @ZlibScan1;
Codec.Scan2 := @ZLibScan2;
Codec.Process := @ZlibProcess;
Codec.Restore := @ZlibRestore;
```

`PrecompMain.Encode`/`Decode` then assembles every unit's `Codec` into a runtime
`Codecs: array of TPrecompressor`. The per-codec lifecycle for a given input chunk is:
**`Init`** once (parses the `-m` method string), then per-stream **`Scan1`** (cheap
first-pass signature match), **`Scan2`** (confirms/measures the exact stream), and
**`Process`** (the actual precompression *plus* the round-trip self-check that's the
whole reversibility guarantee — see
[Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract)). On decode,
**`Restore`** reconstructs the original bytes.

## Where to go next

- [Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract) — the
  mechanism behind `decode(precomp(x)) == x`.
- [Codec Plugin System](Codec-Plugin-System) — how the dynamic-library loading
  (`imports/*.pas`) actually resolves a library at runtime.
- [Build System Internals](Build-System-Internals) — how each `contrib/build-*.sh`
  script produces the artifacts this architecture depends on.
