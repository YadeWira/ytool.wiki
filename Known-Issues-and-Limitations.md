# Known Issues and Limitations

Single consolidated list — other pages link here rather than restating these caveats
inconsistently.

## Unavailable codecs

| Codec | Status | Why |
|---|---|---|
| Oodle | 🔒 Dormant | Proprietary. Loader is open and ready (`-oodle<path>`, the `-oodl#` multi-library attempt); activates only if *you* supply your own `oo2core`/`oo2ext` library. No open-source encoder exists that reliably round-trips arbitrary real-world Oodle streams, so a self-contained open build is not possible. |
| TAK | ❌ Impossible | No open-source **encoder** exists anywhere, only a reverse-engineered decoder (FFmpeg). `decode(precomp(x))==x` requires re-encoding to verify — with nothing to re-encode with, there's no path forward at all, not even a dormant/loader-ready one. |
| `jojpeg` | ❌ Unavailable | No known public source for the library this codec would load. Unlike Oodle, there's no confirmed legal path for a user to supply one either. |

See [Codec Reference](Codec-Reference#closed--unavailable-codecs) for detail.

## gdeflate removed

`gdeflate` (DirectStorage/GPU-decompression codec, `PrecompDStorage.pas`) has been
removed from the codebase entirely (no longer in `ytool.dpr`, no longer registered in
`PrecompMain.pas`, no longer listed by `precomp --help`). It was **dead code in every
FPC build, including Windows**: the unit's real implementation was gated behind
`{$IF DEFINED(MSWINDOWS) AND NOT DEFINED(FPC)}`, which is never true under FPC on any
platform — every FPC build silently got the empty `{$ELSE}` no-op stub. Since
DirectStorage/GDeflate is DirectX-specific with no cross-platform meaning, removing it
outright was preferred over trying to give it a real FPC implementation.

## External-process execution is broken on Linux

Two independent features shell out to an external program, and **both are broken on
Linux** — they raise an exception at runtime rather than running anything:

- The `-e<exe>` external-codec mechanism (`precompressor/PrecompEXE.pas`).
- The legacy `execute` command (`io/IOExecute.pas`, see [Legacy
  Toolkit](Legacy-Toolkit#execute)) — it calls the same underlying `Exec`/`ExecStdin`/
  `ExecStdout`/`ExecStdio` family.

Root cause, same across 4 call sites: this is unported Windows `CreateProcess`/pipe
code, not implemented for POSIX.

- `common/Utils.pas` — the `Exec*` family raises `Exception.Create('... not yet
  implemented on Linux')` outright.
- `precompressor/PrecompUtils.pas` — `PrecompExec*` does the same raise.
- `precompressor/PrecompEXE.pas` — `ExecReadTask`/`ExecMonTask` are empty stub
  procedures (`begin end;`) that compile but do nothing at runtime, marked `TODO:
  TProcess` in a comment.
- `precompressor/PrecompDLL.pas` — plugin-export enumeration only globs `*.dll`, so
  even an already-compiled `.so` plugin wouldn't be found on Linux.

This is a permanent limitation of this migration, not planned for a Linux port —
implementing it for real would mean building fork/exec + pipe plumbing via FPC's
`Process`/`baseunix` units from scratch, which nothing in this codebase currently does.
On Windows (Delphi or FPC), both features work as originally written.

## Legacy toolkit reliability

| Command | Status |
|---|---|
| `find` → `extract` | ✅ Verified bit-exact end-to-end |
| `erase` | ✅ Verified: zeroes exactly the matched byte ranges in-place, rest of the file untouched, size unchanged |
| `generate` | ✅ Consumer identified: `precompressor/PrecompSearch.pas` loads its `YTOOL_DB`-tagged output as a `.xtl` plugin to force a known codec for previously-seen streams |
| `replace` | ⚠️ **Inconsistent exit codes** (`0` vs `2`, no error message) across identical repeated runs — narrowed to a silent worker-error swallow in `common/Threading.pas` (now instrumented with logging, not fixed) |
| `execute` | ❌ **Broken on Linux** (raises an exception, see above); untested with real external tools on Windows beyond confirming it dispatches |

Full detail: [Legacy Toolkit](Legacy-Toolkit).

## Fixed since this page was first written

`LICENSE` previously said `Copyright (c) 2016-2022 Razor12911` while the MIT header in
`ytool.dpr` said `2016-2023` — both now read `2016-2023`.

## No CI

There is no automated CI running `tests/regression.sh` on this repo — see
[Contributing](Contributing). Every verification claim in this wiki (codec round-trips,
the [Testing & Regression Suite](Testing-and-Regression-Suite) pass counts) was run
manually, not by a bot on every commit.

## No performance/benchmark data

No compression-ratio or speed benchmarks have been published for `ytool` — none exist
to publish yet. Not claimed anywhere in this wiki; if you run your own, consider
opening an issue with the numbers.
