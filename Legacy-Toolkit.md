# Legacy Toolkit: find / erase / replace / extract / generate / execute

`ytool` ships six subcommands beyond the core `precomp`/`decode` pair:
`generate`, `find`, `erase`, `replace`, `extract`, `execute`. These are inherited from
xtool's binary-patching feature set — a separate use case (locating and swapping
byte-ranges of a known original file, e.g. for game-modding-style patches) from the
main precompression pipeline. Unlike `precomp`/`decode`, this toolkit was **not**
built with the same reversibility-contract enforcement (see
[Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract)) — its
guarantees are weaker, and this page states plainly what was and wasn't verified.

## `find` → `extract` (verified, bit-exact)

`find [parameters] extracted_streams original_data [decode_data]` scans
`original_data` for byte-ranges matching files in the `extracted_streams` directory,
and writes a `decode_data` file recording every match as a `TEntryStruct1` record
(filename + position + size). `extract decode_data original_data extracted_streams`
reads that same file and reproduces each matched byte-range as a new file.

**This chain was tested end-to-end**: extract streams from a file with `precomp -x`,
run `find` against the same original file, then `extract` using the `decode_data`
`find` produced, and diff the re-extracted files against the originals — byte-identical.
See [Precomp File Format](Precomp-File-Format#legacy-toolkit-formats-contrast) for the
exact record format.

## `erase` (verified, bit-exact)

`erase [parameters] extracted_streams original_data [decode_data]` shares `find`'s
underlying search logic — it correctly locates the same matches `find` does. Unlike
`find`, it's **destructive**: it opens `original_data` itself (not a copy) and does
`SStream.Fill(0, PEntry.Size)` at each match position, overwriting those exact byte
ranges with zeros in place (`io/IOErase.pas:320-333`). It does not truncate, does not
shift any bytes, and the file's size is unchanged.

**Verified end-to-end**: extracted 6 zlib streams (~4KB each) from a 144KB test file
with `precomp -x`, ran `find` on a copy to confirm the same positions, then ran `erase`
on that copy and diffed it byte-by-byte against the untouched original. Every changed
byte fell exactly inside one of the 6 matched ranges (zero diffs outside them), every
byte inside those ranges was `0x00`, and the file size was identical before and after.
`erase` does exactly what its name says, nothing more, nothing less.

## `generate` (consumer identified: `precompressor/PrecompSearch.pas`)

`generate [parameters] extracted_streams original_data database_output` produces a
`YTOOL_DB`-tagged database (CRC32-based stream signatures + `TEntryStruct` match
records + the `-m` codec name used). It is **not** consumed by `extract` — feeding a
`generate`-produced database into `extract` produces no output, confirming those two
formats are genuinely incompatible, not just undocumented.

The real consumer is internal to this repo: `precompressor/PrecompSearch.pas` looks
for `*.xtl` files in the plugins directory, checks the same `YTOOL_DB` magic, and
parses the exact same field order (`SearchInt1`/`SearchInt2`/`Hash`/`HashCount`+hash
list/codec name/`EntryCount`+`TEntryStruct` array) that `generate` writes. If a
`.xtl`'s filename matches the currently-loaded precompression module, it force-selects
that codec (`FORCEDMETHOD`). In short: `generate` builds a stream-signature database
that the **precompression engine itself** loads as a plugin to skip detection and
force a known codec for previously-seen streams — not a standalone patch format for
the `find`/`erase`/`replace`/`extract` side of this toolkit. One gap remains
unconfirmed: nothing in this repo renames/moves the `database_output` file to `.xtl`
in the plugins folder automatically — that packaging step looks like it was manual (or
handled by a build tool from the original xtool) rather than part of `generate` itself.

## `replace` (not reproduced since 0.9.9d — see the update at the end of this section)

`replace [parameters] old_streams new_streams original_data [decode_data]` is the one
command in this toolkit with an actual **confirmed bug symptom**: running it multiple
times with byte-identical arguments produced **inconsistent exit codes** (`0` on some
runs, `2` on others) with no error message printed either way.

Investigation narrowed this without fully confirming the root cause:
- The dispatch-level `except` block in `ytool.dpr` always sets exit code `1` and always
  prints a message — so the observed `2` almost certainly isn't coming from `replace`'s
  own logic at all, but from an unhandled OS/runtime I/O error (classic Free Pascal
  runtime error 2 = file-not-found) surfacing some other way.
- `replace` is the only one of the three that **writes back** to the files it scans
  (`find`/`erase` don't), and it advances its scan position using the hashed/scanned
  size rather than the file's actual size — meaning it re-enters its per-chunk matching
  loop far more times than `find`/`erase` do on the same input, for more exposure to
  any timing-dependent bug.
- **Confirmed real bug, now instrumented (not fixed)**: `common/Threading.pas`'s
  `TTask.Start` unconditionally resets a task's status to "running", even if it had
  finished the prior batch in an *errored* state — so a worker exception in `find`,
  `erase`, or `replace` was being silently overwritten and lost on the next loop
  iteration, never surfacing to the user at all (the `RaiseLastError`/`IsErrored` API
  already existed in `Threading.pas` but nothing called it after `WaitForAll`). All
  three commands now check for an errored task right after `WaitForAll` and log it via
  `WriteLine` before continuing — this doesn't fix the underlying race, but if it fires
  again, it will produce a diagnosable message instead of a silent, unexplained exit
  code.

**Recommendation**: do not build automation around `replace` without first
independently reproducing and diagnosing this — but if it does happen again, check the
output for a `replace: worker #N failed: ...` line first.

**Update 2026-11-27 (0.9.9d)**: 300 runs with byte-identical arguments (`-t1` to `-t4`,
the regression suite's `24_zlib_mixed.bin` streams reversed as the new data): every run
exit 0, every file restored bit-exact by `decode`. Not reproduced. Note that a binary
replaced on disk while it runs gives exactly this kind of noise (exit 126, "permission
denied"): rebuilding `ytool` during such a test was the cause of one false alarm here.

## `execute`

`execute [parameters] input output [exec_syntax]` runs an external program over
chunked input, in parallel across worker threads, capturing stdin/stdout. This is a
general-purpose "run any external tool over my data in parallel chunks" helper, mostly
independent of the reversibility concerns above since it's just a process-execution
harness, not a codec.

**Verified on Linux**: it calls into `common/Utils.pas`'s `Exec`/`ExecStdin`/
`ExecStdout`/`ExecStdio` family, now implemented on Linux via FPC's `TProcess` (see
[Known Issues and Limitations](Known-Issues-and-Limitations#external-process-execution-fixed-on-linux-except-one-loader-gap)).
Verified end-to-end with real external tools (`cat`, `cp`, small shell scripts) across
all four I/O modes (file/stdin/stdout/stdio) via `execute` + `decode`, including a
multi-chunk large file. The `-e<exe>` external-codec mechanism in the precompressor
shares the same underlying fix. On Windows, verification is still limited to
confirming the subcommand dispatches and runs without crashing — it hasn't been
stress-tested there with a variety of real external tools.

Note the `{filein}`/`{fileout}` markers swap their implied filename between the
`execute` and `decode` sides (matching an asymmetric encode/decode tool pair, e.g.
gzip/gunzip) — a tool hardcoding a literal name like `data.in` will only work
one-directionally; use `[filein]`/`[fileout]` (square brackets) to receive the actual
resolved filename as a CLI argument instead.

## Bottom line

`find` → `extract` and `erase` should both be considered production-verified.
`generate` runs correctly but serves a different consumer than `find`/`erase`/`replace`
(see above — it's not part of this toolkit's own manifest format). `replace` has an
observed, unresolved reliability issue. Cross-referenced in
[Known Issues & Limitations](Known-Issues-and-Limitations).
