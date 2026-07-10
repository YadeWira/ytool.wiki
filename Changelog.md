# Changelog

Two categories on this page: items **recreated from xtool's own published notes**
(post-`0.7.9`, since that's where `ytool` starts from — see
[Relationship to xtool](Relationship-to-xtool)), and fixes/work that are **ytool's
own**, not from any xtool release note.

## Recreated from xtool's published notes (0.8.0 → 0.9.7)

### 0.8.0 / 0.8.3 — deduplication performance
Decode-side dedup made up to **4.7× faster** by removing a per-chunk memory-limit
recheck that ran on every duplicate stream (now checked once per decode session
instead); encode-side dedup's internal array growth pattern fixed to avoid repeated
reallocation.

### 0.8.2 — `ceil`/`floor` in the expression parser
Added to `contrib/ParseExpression` so size expressions (e.g. in `-c#`/`-dm#` etc.) can
use these functions.

### 0.8.5 — `-X` (extract only unprocessed streams)
An undocumented variant of `-x<dir>` — see
[CLI Reference](CLI-Reference#undocumented-flags-present-in-source-not-printed-by---help).

### 0.8.6 / 0.9.1 — reassign-stream fixes
Fixed a recursion-guard gap on the *transfer* fallback path (a plugin-requested
codec handoff could recurse indefinitely under certain conditions, unlike the
already-guarded `-r` reassign path) and an uninitialized-variable read in the same
area. See [Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract) for
how reassign/transfer fit into the overall fallback chain.

### 0.9.0 — lzo hardening
Buffer-sizing and error-code-handling fixes in the LZO codec path, including the
`lzo1c`/`lzo2a` copy-paste bug described in
[Codec Reference](Codec-Reference#lzo-lzo1x-lzo2a-lzo1c).

### 0.9.1 — removed the `recompress stream` feature
A feature that was fully removed upstream; recreated by removing the corresponding
code path here too rather than leaving dead functionality behind.

### 0.9.2 — three low-memory levels
`-lm1`/`-lm2`/`-lm3`, trading memory usage for speed at increasing severity.

### 0.9.6 — stream-coverage telemetry, `-oodl#`
Added a percentage figure showing how much of the input ended up covered by detected
streams, and the `-oodl#` multi-library-attempt loader for Oodle — see
[Codec Plugin System](Codec-Plugin-System#oodle-as-the-dormant-by-design-case-study).

### 0.9.7 — reassign moved `-a` → `-r`
The reassign-stream flag changed letter upstream; recreated identically. (This also
happened to be exactly the flag letter freed up by removing `recompress stream` in
`0.9.1` above — a coincidence that made the recreation trivial.)

## Not applicable to an open build

**`-mzstd=zstd147`-style library-variant pinning syntax** — this needs proprietary
multi-DLL infrastructure (picking between several installed versions of a single
closed-source library) with no meaningful open equivalent; there's nothing to pin
between when there's only one open build of each library.

## Beyond the changelog: ytool's own fixes

None of the following came from an xtool release note — these were found and fixed
during this port itself.

### Two dead CLI commands removed
`patch` and `archive` were listed in `--help`'s command list but had **no dispatch
handler anywhere** in `ytool.dpr` — running either did nothing at all, silently. Removed
entirely rather than left as misleading dead entries.

### Windows `WriteLine` headless-pipe bug
`WriteLine` (used for every status/error message) called `WriteConsole()` directly on
Windows, which requires a **real console handle**. Under any redirect, pipe, or
non-interactive SSH session, that handle is a file/pipe instead — `WriteConsole` then
fails silently (no exception, no output, and the process still exits `0` as if
everything worked). Fixed by switching to `WriteLn(ErrOutput, S)` (the same call the
Unix branch already used), which works identically with a real console and also
works redirected.

### WavPack built as a first-class codec
xtool's own changelog only ever mentioned WavPack as an *external plugin transfer
target* (`0.8.6`) — never a codec you could select directly via `-m`. `ytool` built it
as a genuine first-class codec instead (see
[Codec Reference](Codec-Reference#wavpack--wav-wavpack)), since no open-source TAK
encoder exists to pair with the other half of that changelog item.

### srep ported to Windows
`srep`'s Win32 threading backend was entirely missing from the upstream
[Intensity/srep](https://github.com/Intensity/srep) fork (only the Unix side was
kept) — ported from scratch, adapted from the public-domain LZMA SDK's equivalent
implementation. Full story in
[Build System Internals](Build-System-Internals#srep-windows-port).

### New codec: raw LZMA1 stream detection (`-mlzma`)
xtool never had this — not a recreation, a new addition. Detects and recompresses
raw LZMA1 streams (the classic 13-byte-header format used by standalone `.lzma`
files and what `xz --format=lzma` embeds) found anywhere inside a file, verified
against real streams from both `xz` and Python's `lzma` module. See
[Codec Reference](Codec-Reference#raw-lzma1--mlzma).
