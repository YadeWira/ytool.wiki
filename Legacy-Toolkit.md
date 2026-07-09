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

## `erase` (partially verified)

`erase [parameters] extracted_streams original_data [decode_data]` shares `find`'s
underlying search logic (confirmed by reading the source: the matching code is nearly
identical) — it ran and correctly located the same matches `find` did in testing.
**The actual erase/blanking effect on `original_data` was not independently
verified** — i.e. it wasn't confirmed that the bytes at the matched positions are
correctly zeroed/removed in the output. Treat "finds the right streams" as confirmed
and "erases them correctly" as unconfirmed.

## `generate` (real consumer unidentified)

`generate [parameters] extracted_streams original_data database_output` runs and
produces real, non-empty output — but in a **different** on-disk format
(`TEntryStruct`/CRC-based, tagged `YTOOL_DB`) than `find`'s `TEntryStruct1` output.
Despite investigation, nothing in the current codebase was conclusively identified as
consuming `generate`'s output format — it is not the input `extract` expects (verified
by attempting exactly that: feeding a `generate`-produced database into `extract`
produces no output at all, confirming the formats are genuinely incompatible, not just
undocumented). If you're relying on `generate`, verify its actual round-trip behavior
yourself before trusting it in an automated pipeline.

## `replace` (unreliable — disclosed, not fixed)

`replace [parameters] old_streams new_streams original_data [decode_data]` is the one
command in this toolkit with an actual **confirmed bug symptom**: running it multiple
times with byte-identical arguments produced **inconsistent exit codes** (`0` on some
runs, `2` on others) with no error message printed either way. The most likely
explanation is a latent concurrency bug in this ~15-year-old legacy code path (it
launches worker threads the same way `find`/`erase` do, but with a more complex
old-stream/new-stream matching step) — this was **not investigated further** and is
explicitly disclosed here rather than silently left undocumented or claimed to work.

**Recommendation**: do not build automation around `replace` without first
independently reproducing and diagnosing this. If you do investigate it, the
concurrency machinery to look at is the same `TTask`/threading wrapper described in
[Architecture Overview](Architecture-Overview#directory-map) (`common/Threading.pas`),
since `find`/`erase` (which don't show this symptom) share most of the same worker-pool
pattern minus the old/new matching logic that's unique to `replace`.

## `execute`

`execute [parameters] input output [exec_syntax]` runs an external program over
chunked input, in parallel across worker threads, capturing stdin/stdout. This is a
general-purpose "run any external tool over my data in parallel chunks" helper, mostly
independent of the reversibility concerns above since it's just a process-execution
harness, not a codec.

**Broken on Linux**: it calls into `common/Utils.pas`'s `Exec`/`ExecStdin`/
`ExecStdout`/`ExecStdio` family, which raises an exception outright on that platform
(unported Windows `CreateProcess`/pipe code — see [Known Issues and
Limitations](Known-Issues-and-Limitations#external-process-execution-is-broken-on-linux)).
The `-e<exe>` external-codec mechanism in the precompressor shares the exact same root
cause. On Windows, verification was limited to confirming the subcommand dispatches
and runs without crashing — it wasn't stress-tested with a variety of real external
tools.

## Bottom line

Only `find` → `extract` should be considered production-verified. `erase` and
`generate` are "runs, does something plausible, not independently confirmed correct."
`replace` has an observed, unresolved reliability issue. Cross-referenced in
[Known Issues & Limitations](Known-Issues-and-Limitations).
