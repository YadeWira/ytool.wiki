# CLI Reference

`ytool` has exactly 9 subcommands. Run `ytool` with no arguments to list them, and
`ytool help <command>`, `ytool <command> -h` (or `--help`), or `ytool <command>` with no
further arguments, for that command's options. `ytool --version` prints the version alone, on
stdout.

```
$ ytool
ytool 0.9.9l - open-source recreation of xtool, by YadeWira

Usage: ytool <command> [options] <files>

Commands
  precomp    find compressed streams and unpack them into a .ytp file
  decode     rebuild the original from a .ytp file, byte for byte
  analyze    try each codec on a file and recommend a -m combination
  generate   build a database of known streams, a codec for precomp
  find       find where some files sit inside a bigger one
  extract    copy out the files a map from find points to
  erase      blank out those files inside the bigger one
  replace    swap those files for new versions
  execute    run a program on chunks of a file, in parallel

Examples
  ytool precomp -mzlib+zstd+pja game.pak game.ytp
  ytool decode game.ytp game.pak

'ytool help <command>' or 'ytool <command> -h' shows its options;
'ytool --version' prints the version.

Ctrl+C stops a run cleanly: the programs it started stop, and its
temporary files and the unfinished output are deleted (exit code 130).
Temporary files (ytool_<pid>_*) go next to the output; the ones a
killed run left are deleted by the next run.
```

**Output.** Everything but the payload goes to stderr. On a terminal, precomp and decode redraw
one status line (`[=====>    ] 54%  12.3 MB/s  ETA 0:12  streams 340/512  out 45.2 MB`) and then
print a summary; with stderr redirected they print only the summary, as plain text, so a log
holds no escape codes. The summary keeps the lines scripts read: `Streams: X / Y`, one
`  - codec = n (p%)` line per codec, and `Size: A >> B`. `Patched:` appears only when something
was patched. Colours (bold headings and totals) appear only on a terminal, not with `NO_COLOR`
set or `TERM=dumb`, and not on Windows 7, whose console takes no escape sequences. Until
2026-11-26 the stats were a 6-line block redrawn with cursor-up sequences, which also ended up
in redirected logs, and on Windows it went straight to the console, so a redirected run on
Windows had no `Streams:` line at all.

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

`analyze [-full] input` — **exclusive to `ytool`, no equivalent in xtool.** The input
is a file or (0.9.9n) a folder, read as `precomp` reads it. Tries
every codec with its own independent stream detection (`zlib`, `preflate`,
`lz4`, `lz4hc`, `lz4f`, `unity`, `lzo1x`, `lzo2a`, `lzo1c`, `zstd`, `flac`, `wavpack`,
`pja`, `brunsli`, `png`) against the input with a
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
disk I/O on top). By default, inputs larger than 64MB are analyzed on a sample (copied to a
temp file, same subprocess mechanism as everything else), clearly labeled as such in the output.
Since 0.9.9n the sample is 8 pieces of 8MB from all over the input, plus up to 4 pieces of 8MB
that start where a Unity bundle starts, so `-munity` finds its block table. Pass `-full` to force analyzing the whole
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
ytool 0.9.9l - open-source recreation of xtool, by YadeWira

precomp - find compressed streams and unpack them

Usage: ytool precomp [options] input output

  Finds the compressed streams inside input (deflate, JPEG, zstd, lz4...),
  unpacks them and writes output, which a general compressor packs better.
  'ytool decode' rebuilds input from it byte for byte. input or output
  can be - (stdin, stdout). input can be a folder (with its subfolders)
  or a pattern in quotes, "Folder/*.pak" (also in subfolders), so that the
  shell does not expand it.

Examples
  ytool precomp -mzlib+zstd+pja game.pak game.ytp
  ytool precomp -mpreflate+png -t8 -dd -l9 data.bin data.ytp
  ytool precomp -mzlib+pja -zsp2 -chunk4gb MyGame MyGame.ytp
  ytool precomp -mzlib "MyGame/*.pak" paks.ytp
  ytool decode game.ytp game.pak

Codecs (-m, several joined with +)
  deflate     zlib  libdeflate  preflate  png
  JPEG        pja  brunsli
  lz4         lz4  lz4hc  lz4f
  Unity       unity
  zstd        zstd
  lzo         lzo1x  lzo1c  lzo2a
  lzma        lzma  lzip
  audio       flac  wavpack
  Oodle       kraken*  mermaid*  selkie*  hydra*  leviathan*  lzna*
  * library not found next to ytool: that codec does nothing
  Also plugins (.ini, .dll/.so, programs) from ytool's folder, by name.

Scanning
  -m<codecs>           codecs to use (-mzlib+zstd, -mzstd:l19); an unknown one is skipped with a warning
  -d#                  depth: also scan inside unpacked streams [0]
  -c#                  how much of the input is scanned at a time [16mb]
  -r<a>=<b>            process the streams codec a finds with codec b
  -scan                detect only, write nothing: prints "SCAN n streams"

Speed and memory
  -t#                  threads (a number, or a share of the CPUs) [50p]
                       byte-identical .ytp for the same input: only with -t1
  -lm#                 low memory mode, 0-3 [0]
  -p#                  prefetch cache [0mb]
  -T#                  priority, 0 idle .. 6 time critical [3]
  -db#                 decode block size [512mb]

Deduplication
  -dd                  store repeated streams once (in memory)
  -srep[:m#:..]        the same with srep (next to ytool), method m0-m5 and
                       its options: -srep, -srep:m5:l64 (method 3 if not given)
  -osrep[:m#:..]       the same with OSREP, built into ytool (MIT), method m0-m7
                       and its options: -osrep, -osrep:m3:l64, -osrep:align=1
                       (method 6 if not given; m7: also data almost equal;
                       max-distance=64: repeats from 64 MB back at most)
  -dm#                 deduplication memory limit [75p]
  -f                   full scan: no early exit in the dedup hash search
                       legacy, still read: -dd1..5 = -srep:m1..5, -ddo = -osrep,
                       -sp<a:b> and -osp<a:b> their options; ignored next to -srep/-osrep

Output
  -l#[x][:d#][:o#]     compress the result with fast-lzma2, level 1-10 [0]
                       x high compression, d dictionary, o overlap
  -zsp[#[#]]           compress the result with zpaq-std, level 0-5 (bare: 2),
                       and the block, 2^n MiB 0-11 (-zsp36); built in (without bzip3)
  -zsp:ma:<a>[:#]      zpaq-std with one of its algorithms instead of its
                       levels: -zsp:ma:zstd:19, -zsp36:ma:lzma:9 (zstd brotli lzma
                       flzma2 lz bzip2 deflate ppmd bsc lz4 lzav and more: -zsp:ma:list)
  -e<program>          compress the result with a program instead, reading
                       stdin, writing stdout: "-exz -9" (next to ytool or in PATH)
                       -l, -zsp and -e: one of them at most
  -chunk<size>         write the result in parts of that size: output.001,
                       output.002... (-chunk700mb, -chunk4gb)
  -x<dir>              also write every stream found to dir
  -X<dir>              write only the streams that could not be processed
  -o                   optimise decode: drop codec variants already verified

Verification and patching
  -s                   skip stream verification
  -df#[:l#]            accept a stream that differs by up to #, as a patch [5p]
                       l patch compression level 1-22 [1]
  -pa                  patch every stream the level search could not reproduce

Tuning
  -cfg<codec>[:key#]   codec settings: zlib st; zstd wl hl cl sl mm tl st
                       cs ldm lhl lmm lbs lhr; lz4 x b ac ds af (see the wiki)
  -b[#][:n#][:s#]      brute: find the lz4/lz4f/zstd settings of the streams,
                       process nothing [5p of the candidates, n5 matches]
  -lz4<lib>            use that library (also -zstd<lib>, -oodle<lib>)
  -seed<hex>           srep/OSREP seed, 64 hex digits, for reproducible -srep/-osrep

Display
  -v                   verbose: log each stream
  -bar                 print "PROGRESS done total" lines on stderr, for programs

Sizes take kb, mb, gb; shares take p (50p = 50%). Colours: set NO_COLOR to
turn them off. More: https://github.com/YadeWira/ytool/wiki/CLI-Reference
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


### `-nocolor` (0.9.9n)

`-nocolor` or `--no-color`, before or after the command, prints no colours (as `NO_COLOR=1`). On
Windows there are colours only from Windows 10 on.

### `-munity` and the progress lines (0.9.9m)

- **`-munity`** finds the lz4/lz4hc blocks of Unity asset bundles (UnityFS) through the bundle's block
  table and rebuilds them with the lz4 codec. Combine it with others: `-munity+preflate`.
- **`-bar`** also prints `DEDUP <per mille> <pass>` while srep (passes 1 and 2) or OSREP (pass 0)
  runs, and `FINAL <per mille>` while zpaq-std (`-zsp`, 2.22.1 or later) finishes.

### Flag notes

- **`-srep[:m#:...]`, `-osrep[:m#:...]`** (0.9.9j) — one option chooses the deduplicator and
  carries its method and parameters: `-srep` (srep, method 3), `-srep:m5:l64`, `-osrep` (OSREP,
  method 6), `-osrep:m3:l64`, `-osrep:align=1` (long names get `--`). They give the same `.ytp`
  as the older `-dd1`..`-dd5`/`-ddo` with `-sp`/`-osp`, which are still read; given next to
  `-srep`/`-osrep`, the older ones are ignored with a warning. `-srep` with `-osrep`, a method the
  program lacks (`-srep:m9`, `-osrep:m8`) or `-srepx` are errors. OSREP's `-t`, `--temp` and
  `--seed` are ytool's (`-t`, `-seed`) and are skipped with a warning. A srep block above 8 MB
  (`-srep:m3:b16mb`) needs srep 4.01 or later; with an older one precomp refuses it.
  `decode -srep:mem600mb` passes srep's decode options.
  `-osrep:m7` (0.9.9aj) also finds data that is almost the same, such as two versions of a program, and stores the
  difference. Use it with a final compressor (`-l`, `-zsp`). Its `.ytp` files need 0.9.9ai or later to decode.
  `-osrep:max-distance=64` (0.9.9ak; MB, or with `kb`/`mb`/`gb`; `m6` and `m7`) takes no repeat from further back than
  that: decoding needs less memory, and the repeats further away are lost.

- **`-m#`** — the codec/method string. Chain multiple with `+` (e.g. `-mzlib+zstd`).
  See [Codec Reference](Codec-Reference) for every valid name and the full static list
  below.
- **`-dd`** — in-memory deduplication (no external tool needed, works on both
  platforms). `-dd<N>` (e.g. `-dd1`) instead uses an external `srep64`/`srep.exe`
  (not included; see [srep-builds](https://github.com/YadeWira/srep-builds)) if present next to the binary — falls back silently to in-memory dedup
  if it isn't (never a hard failure).
- **`-ddo`, `-osp<params>`** (0.9.9b, preview) — [OSREP](https://github.com/YadeWira/omega-srep)
  (omega-srep, MIT) as the external deduplicator instead of srep. ytool runs
  `osrep [-osp params] [--seed=0x…] -t<N> <file> -` to encode and `osrep -d - -` to decode,
  in the same per-run temporary directory as srep, and fails with osrep's `OSREP: …` line when
  it exits non-zero (2 command line, 3 I/O, 4 bad data). The container records `-ddo`
  (`StoreDD` = 16), so decode needs no option, and asks for `osrep` by name when it is
  missing. Without `-osp` osrep uses its default `-m6` (format v7, `-l512 --align=16`), which
  its author recommends in front of lzma2/zstd and which is frozen since 0.0.15: later
  versions, 1.0 included, read it. `-osp` passes each `:`-separated value with a `-` in
  front (`-ospm3:l64` → `-m3 -l64`, `-osp-align=1` → `--align=1`). `-seed<hex>` becomes
  `--seed=0x<first 16 hex digits>`.
  Binary: the release asset renamed `osrep` / `osrep.exe`, next to ytool: **0.0.17 or later**
  (`OSREP 0.0.17 (2026-11-26)`; sha256 of linux-x86_64 `d3c72db5…78b7`, linux-x86
  `fded491b…1c82`, windows-x86_64 `21c29b09…db2f`, windows-x86 `b7311dc3…6074`; the full
  list is in the release's `SHA256SUMS`). ytool reads `osrep --version` once: from 0.0.17 it
  passes `--temp=<its per-run directory>`, and osrep keeps at most 32 MiB of what comes
  through a pipe in memory and the rest in a file it deletes (also when killed). With 0.0.16
  ytool warns: it holds the whole stream in memory (decode: the size of the deduplicated
  stream plus 12–62 MB; on 32-bit Windows more than ~1.5 GB fails). Both write the same
  bytes.
  Measured on 48 MB with duplicates: `-m6` 9.08 MB in 0.47 s and 92 MB of memory, against
  srep 3.95 `-m3f` 9.25 MB, 0.39 s and 545 MB; osrep decodes with 29 MB.
- **`-l#`** — the *final-stage* compressor (fast-lzma2), applied on top of whatever
  `-m` already precompressed. `-l0` (the default) disables it. Since 0.9.9h a level outside
  1-10 or an unknown option (`-l11`, `-lx`, `-l9:dzz`, `-l9:o99`) is an error that says what
  `-l` takes; before, it was ignored or misread.
- **`-zsp[#[#]]`** (0.9.9g) — the final stage with
  [zpaq-std](https://github.com/YadeWira/zpaq-std) instead: level 0-5 (bare `-zsp` is 2) and,
  as a second digit, the block size 2^n MiB 0-11 (`-zsp36`: level 3, 64 MiB blocks). Built
  in; bzip3 only in the `-plugins` packages (LGPL).
- **`-zsp[#[#]]:ma:<algorithm>[:<level>]`** (0.9.9h) — zpaq-std with one of its 27
  algorithms instead of its levels (`-zsp:ma:zstd:19`, `-zsp36:ma:lzma:9`). The level is
  checked against that algorithm's range; without one it uses the algorithm's default.
  `-zsp:ma:list` lists the algorithms and their ranges. `-l`, `-zsp` and `-e` exclude each
  other.
- **`-chunk<size>`** (0.9.9g) — the result in parts of that size: `output.001`,
  `output.002`... (`-chunk700mb`, `-chunk4gb`). `decode` takes `output.001` or the name
  without the number.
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

### Several codecs without `+` (FreeArc)

Several `-m` options are joined: `-mkraken -mmermaid` is the same as `-mkraken+mermaid`. This helps in
FreeArc, where `+` separates methods. In `arc.ini`, next to `Arc.exe` and `ytool.exe`:

```
[External compressor:ytool]
header    = 0
packcmd   = ytool precomp {-moption } - - <stdin> <stdout>
unpackcmd = ytool decode - - <stdin> <stdout>
```

Keep the space before `}`: without it FreeArc joins the options into one (`-mzlib-mlz4`). Then `:` separates
codecs, and `,` goes before a codec's own options:

```
Arc a -mytool:zlib:zstd:pja+lzma:64m game.arc files
Arc a -mytool:zstd,l19:zlib+lzma game.arc files
```

Tested with FreeArc 0.67.1 (under Wine): packed, extracted and compared.

### `info`, `BYTES` and `-cancel` (0.9.9ag)

For programs that run ytool; a complete example: [Inno Setup installers](Inno-Setup).

- **`ytool info x.ytp`** reads the header only and prints `name=value` lines on stdout: `type` (`folder` or
  `file`), `name` (empty for a folder, or when made from stdin or a URL), `size` (bytes once unpacked),
  `files` (empty folders count too; 1 for a single file), `packed` (all parts together), `codecs`. `size`, and
  a folder's `files`, are `unknown` in a `.ytp` from before 0.9.9ag; `size` also in one made from stdin or a
  URL. Line breaks in a name are shown as `?`.
- **`decode -bar`** also prints `BYTES <written> <total> <read> <.ytp size>`, 0 where the total is not known.
  `PROGRESS` still counts streams.
- **`-cancel:<name>`** (Windows): ytool stops, as with Ctrl+C, when the event `Local\ytool-cancel-<name>` is
  set. The caller can create it first. The exit code is 130.

### Full static `-m` codec/method name list

```
zlib, preflate, png,
lz4, lz4hc, lz4f, unity,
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

### Flags that were not in the old help

The help has listed `-e<program>`, `-X<dir>` and `-seed<hex>` since 2026-11-26. Before, they were
parsed but not printed: `-e` runs an external compressor (looked up next to the binary) instead
of fast-lzma2; `-X` is like `-x` but writes only the streams that could not be processed
(xtool 0.8.5); `-seed` fixes srep's seed so `-dd1`..`-dd5` give the same bytes every run.

## `decode`

```
ytool 0.9.9l - open-source recreation of xtool, by YadeWira

decode - rebuild the original from a .ytp file

Usage: ytool decode [options] input output

  Writes back exactly what precomp read. Codecs and settings come from the
  file: none of precomp's options are needed. input or output can be -.
  A file written in parts (-chunk) is read from its first part, x.ytp.001,
  or from its name without the number.
  A .ytp made from a folder is rebuilt in the folder given as output, made
  if it is not there. A .ytp of one file goes into an existing folder under
  the name it had (.ytp files from 0.9.9i on).

Examples
  ytool decode game.ytp game.pak
  ytool decode MyGame.ytp D:\Games\MyGame
  ytool decode game.ytp D:\Restored
  ytool decode -t4 game.ytp - | sha256sum
  ytool decode game.ytp.001 game.pak

Options
  -t#                  threads (a number, or a share of the CPUs) [50p]
  -T#                  priority, 0 idle .. 6 time critical [3]
  -dm#                 deduplication memory limit [75p]
  -p#                  prefetch cache [0mb]
  -srep:<params>       srep decode parameters: -srep:mem600mb (legacy: -sp)
  -e<program>          the program that unpacks what precomp -e packed: "-exz -d"
  -v                   verbose: log each stream
  -bar                 print "PROGRESS done total" lines on stderr, for programs
```

`decode` is **format-polymorphic**: it reads a magic 4-byte value at the start of
`input` and dispatches to the right decoder based on what it finds (`precomp` output,
or one of the legacy-toolkit formats). See
[Precomp File Format](Precomp-File-Format) for the exact magic values and dispatch
logic.

## `generate`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

generate - build a database of known streams for precomp

Usage: ytool generate [options] streams original database

  Finds each file of the streams folder in original and writes their
  signatures and the codec given with -m. Saved next to ytool as
  <name>.xtl it becomes a codec: precomp -m<name> finds those streams
  by their signatures and processes them with that codec.

Examples
  ytool generate -mzlib streams game.pak game.xtl
  ytool precomp -mgame game.pak game.ytp

Options
  -m<codec>            the codec the streams are processed with
  -c#                  how much of original is searched at a time [16mb]
  -t#                  threads (a number, or a share of the CPUs) [50p]
```

Part of the legacy binary-patching toolkit. See [Legacy Toolkit](Legacy-Toolkit) —
`generate`'s output format is different from `find`'s, and its real consumer in the
codebase was never conclusively identified.

## `find`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

find - find where some files sit inside a bigger one

Usage: ytool find [options] streams original [map]

  Searches original for each file in the streams folder (for example the
  streams precomp -x wrote) and writes map: which file is at which offset.
  extract, and decode after erase, read that map. original is not changed.

Examples
  ytool precomp -mzlib -xstreams game.pak game.ytp
  ytool find streams game.pak game.map

Options
  -c#                  how much of original is searched at a time [16mb]
  -t#                  threads (a number, or a share of the CPUs) [50p]
```

Verified: `find` → `extract` is a real, working, bit-exact chain. See
[Legacy Toolkit](Legacy-Toolkit).

## `erase`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

erase - blank out the places where some files sit inside a bigger one

Usage: ytool erase [options] streams original [map]

  Like find, and then fills each match in original with zeros, in place:
  work on a copy. The size does not change. With map, decode puts the
  streams back: ytool decode map streams original.

Examples
  ytool erase streams game.pak game.map
  ytool decode game.map streams game.pak

Options
  -c#                  how much of original is searched at a time [16mb]
  -t#                  threads (a number, or a share of the CPUs) [50p]
```

Runs and finds matches (shares `find`'s search logic); the actual blanking effect
wasn't independently verified. See [Legacy Toolkit](Legacy-Toolkit).

## `replace`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

replace - swap files inside a bigger one for new versions

Usage: ytool replace [options] old new original [map]

  Finds each file of the old folder in original and writes over it, in place,
  the file with the same name in the new folder (up to the shorter of the
  two). Work on a copy. Known issue: it sometimes exits with code 2.

Examples
  ytool replace old new game.pak game.map

Options
  -c#                  how much of original is searched at a time [16mb]
  -t#                  threads (a number, or a share of the CPUs) [50p]
```

**Known unreliable** — showed inconsistent exit codes across identical repeated
invocations in testing. See [Legacy Toolkit](Legacy-Toolkit#replace) before relying on
this command for anything.

## `extract`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

extract - copy out the files a map points to

Usage: ytool extract map original folder

  Reads the map find or erase wrote and copies each byte range it lists
  from original into folder, one file per entry, with its name.

Examples
  ytool find streams game.pak game.map
  ytool extract game.map game.pak streams2
```

No `Parameters:` section — purely positional. Consumes the `decode_data` file that
`find` (or `erase`) produced. See [Legacy Toolkit](Legacy-Toolkit).

## `execute`

```
ytool 0.9.9i - open-source recreation of xtool, by YadeWira

execute - run a program on chunks of a file, in parallel

Usage: ytool execute [options] input output program [arguments]

  Cuts input in chunks, runs program on each (several at once) and joins
  the results in output. decode gives back input with the reverse program:
  ytool decode output input program [arguments].

  In the arguments, how the program gets and returns each chunk:
  {stdin} {stdout}     through its standard input / output
  {filein} {fileout}   through files, named data.in and data.out
  [filein] [fileout]   through files, with their names passed as arguments

Examples
  ytool execute -c32mb game.pak game.gz gzip -c {stdin} {stdout}
  ytool decode game.gz game.pak gzip -dc {stdin} {stdout}

Options
  -c#                  chunk size [64mb]
  -t#                  threads (a number, or a share of the CPUs) [50p]
```

Runs an external program over chunked input/output with parallel worker threads. The program is looked for next to
ytool and, since 0.9.9ab, in `PATH`. A chunk it fails on is stored as it is, and a warning says how many. Files with
such chunks need 0.9.9ab or later to decode, or `-t1` with an older version.
