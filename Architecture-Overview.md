# Architecture Overview

## Directory map

| Directory | Contents | Purpose |
|---|---|---|
| `common/` | `LibImport.pas`, `Threading.pas`, `Utils.pas` | Cross-cutting infrastructure used everywhere: `LibImport.pas` is the dynamic-library loader every `imports/*.pas` unit builds on (see [Codec Plugin System](Codec-Plugin-System)); `Threading.pas` wraps `TThread`/`TTask` since FPC 3.2.2 lacks Delphi's anonymous methods/closures; `Utils.pas` is a grab-bag of stream classes and helpers imported almost everywhere. |
| `compat/` | `IOUtils.pas`, `Diagnostics.pas`, `TimeSpan.pas` | Small hand-written shims reproducing just the slice of the Delphi RTL/VCL that ytool needs but FPC doesn't ship (`TPath`/`TDirectory`, `TStopwatch`, `TTimeSpan`). |
| `precompressor/` | `PrecompMain.pas` + 16 more units | The precompression engine. `PrecompMain.pas` is the orchestrator (CLI parsing, encode/decode drivers, dedup, progress display); one unit per codec family (`PrecompZLib`, `PrecompLZ4`, `PrecompLZO`, `PrecompZSTD`, `PrecompMedia`, `PrecompOodle`, `PrecompCrypto`, `PrecompINI`/`PrecompINIEx`, `PrecompSearch`, `PrecompDLL`, `PrecompEXE`, `PrecompPackPNG`, `PrecompLZMA`), plus `PrecompAnalyze` (the `analyze` subcommand); `PrecompUtils.pas` holds shared types (`TPrecompressor`, stream-info records, `TDatabase`). |
| `imports/` | 15 units, one per codec's backing library | Thin Pascal bindings that dynamically load third-party libraries (zlib, lz4, lzo, brunsli, packjpg, packmp3, packpng, wavpack, FLAC, preflate, reflate, fast-lzma2, Oodle; `JoJpegDLL` has no public source and never loads) via `common/LibImport.pas`. |
| `io/` | `IOCommon.pas` + 5 more | The legacy binary-patching subsystems (`find`/`erase`/`replace`/`execute`/`decode`-`extract`) — see [Legacy Toolkit](Legacy-Toolkit). |
| `dbgenerator/` | `DbgMain.pas`, `DbgUtils.pas` | The `generate` subcommand. |
| `sources/` | `lz4.pas` | A single vendored pure-Pascal LZ4 port (BSD-2-Clause). |
| `contrib/` | vendored libraries + all build tooling | A **trimmed** mORMot (11 files: `SynCommons`, `SynCrypto`, `SynLZ`, `SynTable`, four FPC units and three `.inc` — not the 976-file framework), `LZ4Delphi`/`ZSTD4Delphi`/`XXHASH4Delphi`/`LZMADelphi` plus the C objects their `{$L}` directives link, `ParseExpression`, vendored preflate C++ sources, `LIBC/` (prebuilt Windows CRT stub objects), `mingw-shims/` (Windows-porting shim — see [Build System Internals](Build-System-Internals)), every `build-*.sh`/`winbuild.ps1` script, and the gitignored `.csrc/` source cache. |
| `tests/` | `regression.sh`, `gen_corpus.py`, `lzo_gen.c` | See [Testing & Regression Suite](Testing-and-Regression-Suite). |
| `vendor/srep/` | Intensity/srep 3.93a beta, **52 files, vendored in full** | The external dedup helper (`-dd<N>`). The one dependency whose source is in the repo rather than cloned: it is frozen since 2014, it needs four local patches, and it is the only one ytool may want to modify rather than just call. `vendor/srep/VENDORED.md` says why it is here and `OMEGA-IMPROVEMENTS.md` records exactly what was taken from the fork and what was left. |

Also at the repo root: `testdata/` (real sample files by format, gitignored) and
`test-files2.tar` (a large gitignored real-world corpus used only when `FULL=1`).

## `ytool.dpr`: entry point & dispatch

The `uses` clause names 56 units with an explicit path: 15 `imports/*.pas` codec
bindings, 17 `precompressor/*.pas`, 6 `io/*.pas`, 2 `dbgenerator/*.pas`, 3 `common/`
units, 11 vendored `contrib/` units, `sources/lz4`, and `InitCode.pas` — plus the RTL
units named without a path (`cthreads` first, the Unix pthreads driver, which must
precede any `TThread`/`TTask` usage, and the `SysUtils`/`Classes`/`Math` family).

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
