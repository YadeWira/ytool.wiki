# CLI Reference

`ytool` has exactly 9 subcommands. Run `ytool` with no arguments to list them; run
`ytool <command>` with no further arguments to print that command's own usage.

```
$ ytool
ytool - open-source recreation of xtool by Razor12911

Available commands:

  analyze
  decode
  erase
  execute
  extract
  find
  generate
  precomp
  replace

Launch program with command to see its usage
```

| Command | Purpose |
|---|---|
| [`analyze`](#analyze) | **ytool-exclusive, no xtool equivalent** — try every codec on a file and recommend a `-m` combination |
| [`precomp`](#precomp) | The core precompressor — detect and re-compress embedded streams |
| [`decode`](#decode) | Restore data processed by `precomp` (format-polymorphic, see below) |
| [`generate`](#generate) | Legacy database generator — see [Legacy Toolkit](Legacy-Toolkit) |
| [`find`](#find) | Legacy stream search — see [Legacy Toolkit](Legacy-Toolkit) |
| [`erase`](#erase) | Legacy in-place stream blanking — see [Legacy Toolkit](Legacy-Toolkit) |
| [`replace`](#replace) | Legacy stream replacement — **flaky, see [Legacy Toolkit](Legacy-Toolkit)** |
| [`extract`](#extract) | Legacy byte-range extraction — see [Legacy Toolkit](Legacy-Toolkit) |
| [`execute`](#execute) | Parallel external-program execution helper |

## `analyze`

`analyze [-full] input` — **exclusive to `ytool`, no equivalent in xtool.** Tries
every codec with its own independent stream detection (`zlib`, `preflate`,
`lz4`, `lz4hc`, `lz4f`, `lzo1x`, `lzo2a`, `lzo1c`, `zstd`, `flac`, `wavpack`,
`pja`, `brunsli`, `png`) against the input file with a
**real compression pass each** (not just signature detection), reports the resulting
size and ratio per codec, and recommends a `-m` combination for `precomp`. Excludes
codecs that only activate via `-r` reassign (`xor`/`aes`/`rc4`, since `PrecompCrypto`'s
own detection is a no-op) and codecs needing a proprietary library not bundled by
default (the Oodle family).

Produces no output file — console report only.

**Sampling on large files**: since every candidate runs a real compression pass, cost
scales with file size × candidate count — on a multi-GB file this can take minutes to
hours (and codecs like `zlib`/`preflate` can temporarily expand real matched streams
to several× the input size before a final compressor would shrink them, adding heavy
disk I/O on top). By default, files larger than 64MB are analyzed by sampling only the
first 64MB (copied to a temp file, same subprocess mechanism as everything else),
clearly labeled as a sample in the output. Pass `-full` to force analyzing the whole
file instead — flags go *before* the positional input path (`analyze -full input`, not
`analyze input -full`), same convention as the rest of the CLI, since the argument
parser treats everything after the first positional as positional too. Measured on a
100MB test file: sample (64MB) ~25s, `-full` (100MB) ~35s — on a multi-GB file the
sampled cost stays roughly fixed instead of scaling to minutes/hours.

**Implementation note**: each trial runs as a separate child process (`ytool precomp
-m<codec> input <tempfile>`, size read back and tempfile discarded), not by calling
the encode pipeline directly in-process multiple times. That pipeline
(`PrecompMain.Encode`) was found to assume it's called at most once per process — a
global flag (`EncFreed`) and several `TMemoryStream`/`TDataStore` globals are never
reset between calls, so a second in-process call reliably crashes with an access
violation. The `EncFreed` reset was fixed anyway (harmless, correct regardless), but
the deeper assumption — that a whole pipeline of once-per-process globals would need
auditing to make truly re-entrant — was too large a change for this feature, so
`analyze` sidesteps it entirely by reusing the same battle-tested single-shot
`precomp` path per trial, via a subprocess.

If two or more winning codecs compete for the *same* stream (e.g. `pja` and
`brunsli` both handle JPEG), the naive union of "all individual winners" isn't always
better than the single best one — `analyze` runs the combined trial too and picks
whichever of the two (combined vs. best single) actually produced the smaller output.

> Two commands you will **not** find here — `patch` and `archive` — used to be listed
> in `--help` but were never wired to any handler; they were removed as dead code. See
> [Changelog](Changelog#beyond-the-changelog).

## `precomp`

```
ytool - open-source recreation of xtool by Razor12911

precomp - data precompressor

Usage:
  ytool precomp [parameters] input output


Parameters:
  -m#  - codecs to use for precompression (separate with "+" if more than one)
  -c#  - scanning range of precompressor [16mb]
  -t#  - number of working threads [50p]
  -d#  - scan depth [0]
  -dd  - use stream deduplication
  -l#  - compression level for fast lzma2 (separate params with ":") [0]
               d# - dictionary size
  -lm# - low memory mode (0-3) [0]
  -s   - skip stream verification
  -v   - enables verbose mode
  -bar - emit machine-parseable "PROGRESS done total" lines to stderr,
               flushed per-line (bytes for precomp, streams for decode)
  -scan - detect only, no output: prints "SCAN n streams" to stderr
               and exits. Cheaper than a real precomp pass --
               skips every codec's actual recompression, just the
               magic/structural scan that finds candidates. Depth-0 only
               (streams nested inside another compressed container are
               not found without doing the real pass).
               Needs -m<codecs> like a real precomp pass -- without
               it, nothing is enabled to detect and it reports 0.
  -df# - set patching threshold to accept streams [5p]
               l# - patch compression level (1-22) [1]
  -x#  - extract streams to directory path
  -dm# - deduplication memory usage limit (#=size) [75p]
  -db# - decode block size [512mb]
  -sp# - srep parameters (separate params with ":")
  -p#  - prefetch cache [0mb]
  -r#  - reassign streams detected to another codec
  -f   - full scan (disables early-exit in dedup hash search)
  -pa  - patch all streams the level search could not reproduce
  -o   - optimise decode (drop already-verified codec variants)
  -T#  - process/thread priority (0=idle .. 6=time critical) [3]

  -lz4#, -zstd#, -oodle# - specify custom library name
```

> **How this differs from xtool 0.9.9's own help.** The `xtool_099_hotifx.7z` binary
> was unpacked and its help text read directly, so the differences below are measured
> rather than inferred:
>
> | 0.9.9 | `ytool` | Effect |
> |---|---|---|
> | `-lm#` (0–3) | `-lm#` (0–3) | Parses the same (`PrecompMain.pas` reads `S[2]`, default 1), but only `-lm3` measurably lowers memory: peak RSS on a 20 MB input (`-c64mb -t4`) was 55.7 MB without it, 53.2 / 55.3 / 30.3 MB with `-lm1` / `-lm2` / `-lm3`. `-lm0` is off, the default (until 2026-11-25 it switched level 1 on). |
> | `-pf#` | `-p#` | `-pf32mb` is accepted and **silently ignored**: `-p` matches by prefix, the remainder fails the "must start with a digit" guard, and the cache stays 0 MB. Upstream renamed prefetch to `-pf#` in 0.9.9 (see the note further down); renaming here would break every existing `-p` command line, so it is left as a documented divergence. |
> | `-t#` documented as `-t#`, `-T` as a separate priority flag | `-t#` and `-T#` | Same split, same ranges. |
> | `brute` subcommand | absent | Not implemented. Its semantics are unknown: `xtool.exe brute` prints nothing with no arguments, with `-h` or with an input file — tried under Wine through a pty, which does show every other command's help (0.9.9 writes through `WriteConsole`, so a plain redirect captures nothing). |
> | `-r#` with `;` between reassignments | same | `-rA=B` maps as in 0.9.9 since 2026-11-25 (A's streams go to B instead of A). `-rzlib=zlib` still differs: 0 / 149 in 0.9.9, 135 / 149 here (ytool searches levels). |
> | `-x#` / `-X` for failed streams | same | Byte-identical to 0.9.9: `-x` 149 / 149 files on a real 1.5 MB zip, `-X` the same 14 (149 − 135 processed). Until 2026-11-25 `-X` extracted on every failed *level attempt*, so streams that failed at one level and succeeded at another were extracted too (24 files instead of 14); `tests/regression.sh` now checks it. |
>
> Flags present here but not in 0.9.9: `-bar` and `-scan` (both diagnostics added by this
> port), and `analyze` (a whole subcommand, see above).


### Flag notes

- **`-m#`** — the codec/method string. Chain multiple with `+` (e.g. `-mzlib+zstd`).
  See [Codec Reference](Codec-Reference) for every valid name and the full static list
  below.
- **`-dd`** — in-memory deduplication (no external tool needed, works on both
  platforms). `-dd<N>` (e.g. `-dd1`) instead uses an external `srep64`/`srep.exe`
  (not included; see [srep-builds](https://github.com/YadeWira/srep-builds)) if present next to the binary — falls back silently to in-memory dedup
  if it isn't (never a hard failure).
- **`-l#`** — the *final-stage* compressor (fast-lzma2), applied on top of whatever
  `-m` already precompressed. `-l0` (the default) disables it.
- **`-r#`** — `-rA=B` (entries separated by `;`, as in 0.9.9: `-rzstd=zstd;ue3=lz4hc`):
  streams codec A detects are processed with B instead, and A is not tried. A B that
  cannot use them leaves them as they are (`-mzlib -rzlib=lzo1x`: 0 processed). An entry
  without `=` is ytool's own: a codec to retry a stream with when its detecting codec
  fails (`-mzlib -rpreflate` recovers the 14 streams zlib cannot rebuild in a real zip;
  0.9.9 ignores the form).
- **`-lz4#` / `-zstd#` / `-oodle#`** — point a codec at a specific library file instead
  of the bundled/system default. `-oodle<path>` is also how you activate the Oodle
  codec at all, since no library ships with `ytool` (see
  [Codec Reference](Codec-Reference#oodle)). **All three are repeatable** (xtool
  0.9.9): each occurrence adds a candidate, tried in the order given until one loads,
  then the bundled library, then — for lz4 and zstd on Linux — the system one. This is
  fallback ordering, not several libraries held open at once. Absolute paths work: an
  older version prepended the executable's directory to any path without a drive
  letter, so `-lz4/tmp/x.so` opened `<exedir>/tmp/x.so`, failed, and silently fell back
  to the system library.
- **`-pa`** — patch all streams the level search could not reproduce (xtool 0.9.9).
  The patch fallback in the codecs with a level search was gated on the stream being
  predicted or on exactly one candidate level remaining; with the default candidate
  lists (22 for zstd, 12 for lz4) that never held, so a stream that failed by a few
  bytes was stored literally instead of patched. `-pa` lifts that condition only:
  `-df#` still decides whether a given patch is accepted. It does not rescue streams
  whose re-encode shares nothing with the original — measured on a zstd level-9 frame,
  the patch came out larger than the stream itself and was correctly refused.
- **`-p#` and `-c#` prefix collisions.** Flags are matched by prefix, so `-p` used to
  swallow `-pa` (taking `a` as a size) and `-c` would swallow `-cfg…`; both now ignore
  a remainder that does not start with a digit. Separately, **`-p8mb` fails** — exit 1
  and a 22-byte output — while 1, 2, 4, 16, 32, 64 and 256 MB work. Pre-existing,
  loud, not yet investigated. xtool 0.9.9 renamed prefetch to `-pf#`, which avoids the
  collision at the source.
- **`-sp#` is a pass-through.** Each `:`-separated parameter is forwarded to the srep
  helper verbatim, prefixed with `-`. `ytool` itself sends only `-m`, `-t` and
  stdin/stdout. So options `ytool` never uses still reach the helper, and a helper
  upgrade can break them without any change here. Measured by omega-srep's maintainer
  with this exact invocation on its 1.0.7 release: `-spindex=…` compresses with exit 0
  into a stream that can never be decompressed, and `-spc3` dies with `SIGFPE`, exit
  136 and no message. `ytool` currently discards the helper's stderr on the
  decompression side, so neither would reach the user as anything but a broken pipe.

### Full static `-m` codec/method name list

```
zlib, preflate, png,
lz4, lz4hc, lz4f,
lzo1x, lzo2a, lzo1c,
zstd, lzma,
flac, pja, brunsli, wavpack,
lzna, kraken, mermaid, selkie, hydra, leviathan,
xor, aes, rc4,
none
```

Removed in 0.9.9a, and now unknown methods (`Method '...' not found`, exit 1):
`reflate`, `packjpg` (replaced by `pja`), `jojpeg`, `packpng` and `packmp3`. See
[Codec Reference](Codec-Reference).

A few codec units (`PrecompINI`, `PrecompINIEx`, `PrecompSearch`, `PrecompDLL`,
`PrecompEXE`) register their names **dynamically at runtime** from an external `.ini`
config matching the binary's own filename, rather than from a fixed list in source —
those names depend entirely on whatever config file (if any) is shipped alongside your
binary, and can't be enumerated here.

### Undocumented flags (present in source, not printed by `--help`)

Two flags are parsed by `precomp` but don't appear in its printed usage text:

- **`-e<name>`** — use an external compressor executable (looked up as
  `<PluginsPath>/<name>`) for the final compression stage instead of the built-in
  fast-lzma2 (`-l#`). Only activates if the named executable actually exists next to
  the binary.
- **`-X<dir>`** — like `-x<dir>` (extract detected streams), but extracts *only*
  streams that failed to be processed, instead of every detected stream. Recreates
  xtool's `0.8.5` changelog item — see [Changelog](Changelog).

## `decode`

```
ytool - open-source recreation of xtool by Razor12911

decode - restores data processed by ytool

Usage:
  ytool decode input [decode_data] output

Parameters:
  t# - number of working threads [Threads/2]
```

`decode` is **format-polymorphic**: it reads a magic 4-byte value at the start of
`input` and dispatches to the right decoder based on what it finds (`precomp` output,
or one of the legacy-toolkit formats). See
[Precomp File Format](Precomp-File-Format) for the exact magic values and dispatch
logic.

## `generate`

```
ytool - open-source recreation of xtool by Razor12911

generate - database generator

Usage:
  ytool generate [parameters] extracted_streams original_data database_output


Parameters:
  -m#  - codec to use for precompression
  -c#  - scanning range [16mb]
  -t#  - number of working threads [50p]
```

Part of the legacy binary-patching toolkit. See [Legacy Toolkit](Legacy-Toolkit) —
`generate`'s output format is different from `find`'s, and its real consumer in the
codebase was never conclusively identified.

## `find`

```
ytool - open-source recreation of xtool by Razor12911

find - search for sectors within files

Usage:
  ytool find [parameters] extracted_streams original_data [decode_data]


Parameters:
  -c#  - scanning range [16mb]
  -t#  - number of working threads [50p]
```

Verified: `find` → `extract` is a real, working, bit-exact chain. See
[Legacy Toolkit](Legacy-Toolkit).

## `erase`

```
ytool - open-source recreation of xtool by Razor12911

erase - blank out sectors within files

Usage:
  ytool erase [parameters] extracted_streams original_data [decode_data]


Parameters:
  -c#  - scanning range [16mb]
  -t#  - number of working threads [50p]
```

Runs and finds matches (shares `find`'s search logic); the actual blanking effect
wasn't independently verified. See [Legacy Toolkit](Legacy-Toolkit).

## `replace`

```
ytool - open-source recreation of xtool by Razor12911

replace - replace sectors with another within files

Usage:
  ytool replace [parameters] old_streams new_streams original_data [decode_data]


Parameters:
  -c#  - scanning range [16mb]
  -t#  - number of working threads [50p]
```

**Known unreliable** — showed inconsistent exit codes across identical repeated
invocations in testing. See [Legacy Toolkit](Legacy-Toolkit#replace) before relying on
this command for anything.

## `extract`

```
ytool - open-source recreation of xtool by Razor12911

extract - extract sectors from files

Usage:
  ytool extract decode_data original_data extracted_streams 
```

No `Parameters:` section — purely positional. Consumes the `decode_data` file that
`find` (or `erase`) produced. See [Legacy Toolkit](Legacy-Toolkit).

## `execute`

```
ytool - open-source recreation of xtool by Razor12911

execute - parallel program execution

Usage:
  ytool execute [parameters] input output [exec_syntax]


Parameters:
  -c#  - chunk size [64mb]
  -t#  - number of working threads [50p]
```

Runs an external program over chunked input/output with parallel worker threads.
