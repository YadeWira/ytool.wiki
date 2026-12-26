# Changelog

Two categories on this page: items **recreated from xtool's own published notes**
(post-`0.7.9`, since that's where `ytool` starts from — see
[Relationship to xtool](Relationship-to-xtool)), and fixes/work that are **ytool's
own**, not from any xtool release note.

## Recreated from xtool's published notes (0.8.0 → 0.9.9)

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

### 0.9.9 — `-pa` (patch all streams)
Lifts the condition that gated the patch fallback on a stream being predicted or on a
single candidate level remaining; with the default candidate lists (22 for zstd, 12 for
lz4) that never held in a normal scan. `-df#` still decides acceptance. Verified by
instrumenting both ends: without the flag the branch never runs, with it the patch is
built. It does not rescue streams whose re-encode shares nothing with the original — on a
zstd level-9 frame the patch came out larger than the stream and was refused, correctly.
Adding it exposed a prefix collision: `-p` swallowed `-pa` as a size. Guarded; upstream
avoided it by renaming prefetch to `-pf#`.

### 0.9.9 — `-lz4` / `-zstd` repeatable
Each occurrence adds a candidate library, tried in order until one loads. Two things had to
move first: the system fallback lived inside `Init`, so a failing candidate still landed
on the distro library and set `DLLLoaded`, making every later candidate unreachable; and
moving the soname into the candidate list sent it through `ExpandPath`, which turned
`libzstd.so.1` into `<exedir>/libzstd.so.1` and silently disabled `-mzstd`.

### 0.9.9 — detailed stream composition
Under `Streams:`, one row per codec and level, in order of first appearance:
`- zlib:l98 = 2 (49.51%)`. The label is the codec plus the first field of its parameters;
the percentage is those streams' own size over the input size. Rows are counted when a
stream is processed and taken back if the stream is later dropped, as `Streams:` is.
Compared with 0.9.9_hotfix5 under Wine on 53 files with `-mzlib`: same rows, counts,
percentages and order on all 53. The banner also prints `Version` and
`Processing input:`, as 0.9.9 does.

### 0.9.9 — not yet recreated
The `xtool_099_hotifx.7z` binary (password `123`) was unpacked so this list could be
audited against the real thing. What that showed:

- **`-cfg<codec>`** — sub-key names are recoverable from the binary (`-cfgzlib`,
  `-cfglz4ac`/`-cfglz4af`/`-cfglz4`, `-cfgzstdwl`/`-cfgzstd`, `-cfgoodle`/`-cfgoodleds`,
  plus the autocomplete strings `Possible parameters:` and `No possible parameters
  match`), but what each one *means* is not: 0.9.9 prints no help for them. They do
  change behaviour — measured, `-mzlib -cfgzlib` on a file where plain `-mzlib` processes
  6 / 6 reports `Streams: 0 / 0` — so finding out needs reverse engineering, not guessing.
- **`ogg`** (`vorbis`, `opus`), **`bink`**, **`wwise`** scanners — no open encoder exists
  for any of the three that could reproduce the bitstream. This is the same wall as TAK
  and jojpeg, not a matter of effort.
- **`brute`** — a *top-level subcommand* in 0.9.9 (`Available commands` lists it beside
  `decode` and `precomp`), not a flag. Its semantics are unknown for the reason above.
- **`packjpg` / `jojpeg` removal** — 0.9.9 dropped both; the internal codec list is
  `zlib png lz4f zstd kraken mermaid leviathan gdeflate flac wwise brunsli mp3 ogg bink`.
  `ytool` kept `-mpackjpg` while the fork worked; since 0.9.9a packJPG is replaced by
  PJA (`-mpja`) and `jojpeg`, never buildable here, is removed.

Its `gdeflate` scanner is out of scope by design (see
[Known Issues](Known-Issues-and-Limitations#gdeflate-removed)).

## Library-variant selection — applicable, not implemented

This page used to file **`-mzstd=zstd147`-style library-variant selection** under "not
applicable to an open build", reasoning that there is only one open build of each library
and so nothing to choose between. Both halves turned out wrong. xtool 0.9.9 ships three
open zstd builds (1.3.0, 1.4.5, 1.5.7) and three open lz4 builds (1.8.0, 1.8.3, 1.9.4).
And the choice matters for correctness: lz4 1.9.4 and 1.10.0 emit different bytes at the
same level because `LZ4HC_CLEVEL_MIN` moved from 3 to 2, so a stream written by one cannot
always be reproduced by the other. Reproducing streams from many producers is exactly what
several versions are for. `ytool`'s repeatable `-lz4`/`-zstd` is fallback ordering, not
per-stream variant selection; the latter is open work.

## September 2026 — dead codecs, pins, and container integrity

The theme of this cycle: **a bit-exact round-trip does not show that a codec works**, because
a failing codec stores its stream literally and a literal store round-trips. Most of what
follows was found by asserting engagement instead.

- **`-mzstd` was dead.** `Scan1` never read the frame header; the re-encode omitted the
  content checksum the CLI writes by default, so every CLI-written frame was stored
  literally. The suite never named `-mzstd`. Fixed; streaming path (`-mzstd:b#`) also made
  able to reproduce CLI frames (pledged source size, no per-chunk flush, and
  `ZSTD_compressStream2`, since libzstd no longer exports the old experimental name).
- **`-mlz4f` declined ordinary files**: a destination bound 4 bytes short whenever a
  checksum was present, and a level search that skipped the CLI's default fast level.
- **Linux ships its own `liblz4.so`** instead of relying on the distro's, because lz4
  versions disagree at the same level.
- **Engagement assertions** (`CODEC_EXPECT`, `STAGE_EXPECT`) and CLI-shaped test material.
- **Every dependency behind an enforced pin** (`contrib/pin-repo.sh`), and a release script
  with one gate per defect that had shipped (`contrib/package-release.sh`).
- **CI had not run for three commits**: a duplicate `env:` key made GitHub reject the
  workflow outright. Introduced by the commit that added the dead-codec assertion.
- **Container integrity (`XTP1`).** Per-stream xxh3_128 in `TStreamHeader`, verified on
  decode; before it, 40 of 40 single-byte corruptions decoded with exit 0 and wrong data.
  Streams only — literal passthrough is still uncovered.
- **Absolute paths**: `ExpandPath` treated any path without a drive letter as relative, and
  a second defect in `PluginsPath` had been cancelling it out. Fixing one exposed the
  other.
- **Removed** a stderr scrape that reported a constant zero to the user, and `-mreflate`
  from the test matrix, where it exercised nothing.

## December 2026 — 0.9.9am

Corrections; the formats are those of 0.9.9al.

- **`decode`'s bar stood at 100% for a good part of the time** with `-zsp` and `-osrep`: it only counted what was read. Half of it is now what is read and half what is written, also in ytool-gui.
- **`-mpreflate` with no memory left** ended ytool with exit code 134.
- **A `.ytp` made with `-zsp` whose checksum is damaged** was unpacked with exit code 0; it is an error now.
- On Linux, a new thread is only started if there is memory for it: without it, ytool could crash or hang.
- `decode` says why zpaq-std or the `-e` program failed, and not only "Stream read error".
- The first line says whether this ytool is the 32-bit or the 64-bit one, and `precomp` warns when ytool itself is one of the input files.
- **PJA 0.9.24** (`-mpja`): the same files, byte for byte.

## December 2026 — 0.9.9al

The formats of 0.9.9aj.

- **PJA 0.9.23** (`-mpja`): the same files with a little less memory (79 pictures, 23 MB, compressing: 272 to 257 MB with
  `-t1`, 514 to 487 MB with `-t8`).

## December 2026 — 0.9.9ak

The formats of 0.9.9aj.

- **POA 0.7.1**: the same files; `-mfsb` faster and with less memory, `-mpoa` about 4 times faster in a 32-bit ytool.
- **`-osrep:max-distance=64`** (`m6`, `m7`): no repeat is taken from further back than that; decoding needs less memory.
- **OSREP 1.3.2**: `m7` keeps exact repeats from 256 bytes on.
- **With no memory left**: `precomp -l` never ended; ytool could end with exit code 217 and no message, with an "Access
  violation", or with an empty output file. They are clear errors now, with exit code 1.
- `-b` for zstd says when it did not have the memory to try every setting.

## December 2026 — 0.9.9aj

A `.ytp` made with `-osrep:m7` needs 0.9.9ai or later to decode; the rest is the format of 0.9.9ai.

- **`-osrep:m7`**: deduplication that also finds data that is almost the same, and stores the differences. Five versions
  of ytool (113 MB, `-mzlib`): 26.0 MB, 49.3 with `m6`; with `-l9`, 11.2 and 12.7 MB. `m6` is still the default.
- **OSREP 1.3.0** inside: the format of `m7` is frozen; the other methods write the same files.

## December 2026 — 0.9.9ai

A `.ytp` made with `-mfsb` or `-mpoa` needs 0.9.9ai or later to decode; the rest is the format of 0.9.9ah.

- **`decode` with several threads** goes on with the blocks that follow while the slowest stream of a block finishes.
  `YTOOL_AHEAD=<MB>` in the environment sets how much is read ahead (512 MB at most by default, 64 MB on 32 bits; 0: off).
- **POA 0.7.0** (`-mfsb`, `-mpoa`): smaller files; Vorbis in about half the time. TUNIC with `-munity+fsb -t16`: `precomp`
  445 → 266 s, `decode` 712 → 134 s.
- **OSREP 1.2.0** inside: the same files; `m1`, `m2` and `dup` need less memory to compress, and the 32-bit ytool takes
  2 GiB or more with them.
- A `.ytp` with data of a newer PJA, PPA, PMPA or POA says so.

## December 2026 — 0.9.9ah

Same `.ytp` format as 0.9.9ag.

- **Patterns (`"folder/*"`), `find`, `erase`, `replace` and `generate`:** a subfolder that cannot be read was left out without a word. It is an error now, as it already was with a folder as the input. A link back to a folder above it is skipped with a warning (before, the same files were taken again and again), and so are `System Volume Information` and `lost+found`. On Linux, files in hidden folders are now included.
- **Patterns on Linux:** a file with `\` in its name was stored empty under another name. It is an error now, as with a folder. A fifo was stored as an empty file; it is skipped with a warning, like a link to nothing.
- **A full temporary folder** while a plugin (or a `.ini` format) was reading ahead: part of the input was lost, and `precomp` ended with code 0. It is an error now. All older versions have this.
- **`-e` and `-zsp`:** when the final compressor stopped early, ytool only said "Stream write error". It now shows which program failed, its exit code and its last message.
- **Linux:** when the disk filled up while a folder was being unpacked, ytool stopped with "Access violation". It now names the file and says that there is no space left.
- A failed or cancelled decode also removes the parent folders it had made.
- **Plugins that use resources:** some gave a `.ytp` that did not decode, with exit code 0: when the plugin added a resource in its Init and others later, when it added large files as resources with several threads, or when it added more than `decode` accepts (it gets an error now). Files made with a resource in Init decode now, also those already made.
- **ytool-gui:** working out the size of a folder no longer goes round in links that point back to it.
- A warning when a stream format (`.ini`) uses a codec that is not there: its streams were left as they are without a word.
- The help says that `-osrep` uses method 6 if none is given.

## December 2026 — 0.9.9ag

Same `.ytp` format as 0.9.9af, with the original size added to the header.

- **For installers:** `ytool info x.ytp` (size and more, as `name=value` lines), `BYTES` lines in `decode -bar`, and
  `-cancel:<name>` (Windows). Complete example: [Inno Setup installers](Inno-Setup).
- **ytool-gui:** the bar of Unpack counts bytes.
- OSREP 1.1.2 inside. In the 32-bit ytool, `-osrep:m6:l32` with more than 4 GiB says how much memory it needs (it was
  an "Access violation").
- **A read error in the middle of the input** was taken for its end: a shorter `.ytp` and code 0. It is an error now.
- **Windows:** a cancelled run no longer leaves `ytool_..._lib.tmp` in the temporary folder.
- A `.ytp` read from a URL whose server cannot send parts of a file: an error, not a crash.
- A warning when the input file changes while ytool reads it.

## December 2026 — 0.9.9af

Same `.ytp` format as 0.9.9ae.

- **zstd: `.ytp` files that could not be decoded.** `precomp -mzstd` could write one and end without an error; seen in
  every version checked, 0.9.9c to 0.9.9ae. A frame that did not fit at some level spoiled the settings of the next
  one; repeated frames, one level, `-pa` and `-o` had their own cases. Check old files with `ytool decode file.ytp`.
- **Decoding with several threads** could fail or never end with many very small blocks (`-d1` or more, `-db1kb`); the
  files are good. A damaged `.ytp` with nested streams could decode to wrong bytes with no error: it is an error now.
- Codecs that are a program (`ytool.ini`), and patches of streams under 512 bytes, could give a `.ytp` that did not
  decode; this version also decodes the ones already written.
- **Windows, `precomp -e`:** the last bytes could be lost with no error when ytool's own output was slow.
- A full disk, or a reader that goes away, could leave ytool waiting for ever with `-zsp`, `-e` or `-srep`.
- A folder that cannot be read is an error (it was packed empty, without a word); so is a folder given as the output of
  `precomp` or `execute`.
- **Wine:** `-osrep`, `-srep`, `-X` and decoding a folder work again on the `Z:` drive (broken since 0.9.9ac), and
  linked folders work as input and output.
- **Windows:** a link back to a folder above it is skipped, with a warning, when packing a folder; path limits count
  characters, not bytes.
- The clean-up after a failed decode no longer touches a link to a missing folder.

## December 2026 — 0.9.9ae

Same `.ytp` format as 0.9.9ad.

- **OSREP 1.0.0** inside (was 0.1.2), its first stable release: the same `.ytp` files, and less memory to decode
  method 6 when the data has very long repeats.
- Known issue, since 0.9.9ac: under Wine, `-osrep` fails when the output is on the `Z:` drive, and so does decoding a
  folder to a full `Z:` path. Work on `C:`, or use the Linux program.

## December 2026 — 0.9.9ad

Same `.ytp` format as 0.9.9ac.

- **Data loss fixed (OSREP 0.1.2):** `-osrep:m1`, `-osrep:m2` and the `dup` option with 2 GiB or more reaching OSREP gave a `.ytp`
  that cannot be decoded, with exit code 0. Affected: 0.9.9c to 0.9.9ac. Such files cannot be recovered: make them again
  from the originals. Methods 0 and 3 to 6 (6 is the default) without `dup`, and `-srep`, were not affected.
- 32-bit programs: those three refuse 2 GiB or more (they keep all the data in memory).
- `-osrep` ends with an error when its output cannot be written (disk full); it waited for ever.
- zpaq-std 2.26.1: a fix for lz5 in 32-bit programs.

## December 2026 — 0.9.9ac

Same `.ytp` format as 0.9.9ab, and the same behaviour.

- **FPC 3.2.4** in all the packages (3.2.2 before; the sources compile with both). `IComparer`'s `Compare` takes
  `const` in 3.2.4 and `constref` in 3.2.2.
- **The Windows programs are compiled on Linux**, with FPC's own Windows compiler under Wine:
  `contrib/winbuild-wine.sh`. They are still tested on real Windows 10 and Windows 7.
- Linux x86: the program is stripped, as the x64 one was (17.4 to 14.7 MB).
- plzo 0.2.1: the units ytool uses did not change.

## December 2026 — 0.9.9ab

Same `.ytp` format as 0.9.9aa.

- **`execute` files could decode to a different file, with exit code 0.** A chunk the program failed on is stored
  as it is; `decode` with more than one thread wrote it at once, ahead of the chunks before it. It waits for its
  turn now. The files are fine: this version decodes them, and so do older ones with `-t1`. `precomp` never had it.
- **`execute` looks for the program in `PATH` too**, not only next to ytool; one that is nowhere is an error before
  the output is opened (every chunk was stored without a word). The chunks the program failed on are counted in a
  warning.
- `execute ... gzip -c {stdin} {stdout}`, the example in the help, was refused: `-c` was taken for ytool's.
- Options written together (`-mzlib-mlz4`) stop with an error that shows where the space is missing.
- `-zsp:ma:list` prints the algorithms with their levels and needs no files. An out-of-range zstd level gives a
  warning.
- plzo 0.2.0: the units ytool uses did not change.
- Tests: `tests/regression.sh` has 871 checks; the Windows kit covers `execute`.

## December 2026 — 0.9.9aa

Same `.ytp` format as 0.9.9z.

- **`-mpoa` and `-mfsb`: a second thread for POA's check** when one of `-t`'s threads has nothing left to do
  (`SpareThread` in `PrecompMain`). Same bytes, never more threads than `-t`; not in the 32-bit builds. One
  2.6 MB `.flac` with `-t16`: 4.5 to 2.7 s, 104 to 191 MB of memory. `-mfsb` gains little.
- **PJA 0.9.22**: less memory (45 MB of photos, `-t8`: 660 to 557 MB compressing, 425 to 377 MB decoding).
- PPA 0.9.3, PMPA 0.9.3, POA 0.6.1 and zpaq-std 2.26.0: the same bytes as before.
- Tests: `tests/regression.sh` has 866 checks.

## December 2026 — 0.9.9z

Same `.ytp` format as 0.9.9y.

- **Fixed: several Oodle codecs together** (`PrecompOodle`, issue #3). A stream names its decoder, not its
  compressor: Mermaid and Selkie share one, and Hydra uses the others'. With `-mmermaid+selkie` every such
  stream was tried only as Mermaid's, and with `-mhydra` and any other, only as Hydra's; the rest stayed
  raw (no data lost, larger output). Now each stream is tried with every codec asked for that can write it,
  starting with the one of Mermaid and Selkie that worked last.
- Tests: `tests/helpers/fakeoodle.c`, a stand-in library, in `tests/regression.sh` (865 checks) and in the
  Windows kit. Not tested with the real Oodle.

## December 2026 — 0.9.9y

A `.ytp` made with `-mpoa` needs 0.9.9y or later; any other stays as it was.

- **`-mpoa`** (`PrecompPOA`, `POADLL`): whole `.flac` files, with their tags and covers, through POA 0.6.0.
  The end of a file is found by walking its frames (CRC-8 and CRC-16); damaged or cut files go up to
  their last whole frame. About 7% smaller on POA's set of 19 real files; slow, hundreds of KB/s a
  thread. `analyze` and the window know it.
- **POA 0.6.0** (from 0.5.0): `-mfsb` writes the same bytes.
- Tests: `81_flac_files.bin` in `tests/regression.sh` (864 checks) and `.flac` files in the Windows kit.

## December 2026 — 0.9.9x

Same `.ytp` format as 0.9.9w.

- **`-mlzma`**: a candidate must start like a range coder (first byte 0, not all zeros) and its stream
  must end the range coder; other data is no longer compressed again. A mixed 218 MB tar: 23 -> 2.9 s
  (16 threads), 44 -> 7.5 s (one), the same result on real streams.
- **`-mlzo1x`, `-mlzo1c`, `-mlzo2a`**: the scan remembers the next end mark (52 -> 40 s of CPU on a 40 MB
  sample with `-mlzo1x`, the same bytes). Decoding `-mflac`: a 32 MB WAV, 0.94 -> 0.62 s.
- **Fixed: damaged `.ytp`** could crash `decode` (`-mflac`) or make it read outside its memory (`-mlz4`);
  sizes and codec numbers are now checked before use, and it stops with an error.
- **Fixed, outputs on Linux**: a FIFO or `>(...)` hung; a failed `decode` deleted a symbolic link and left
  the half-written file; several ytool could not write to `/dev/null` at once.
- **OSREP 0.1.0** for `-ddo`: the same bytes, about 10% less memory compressing.

## December 2026 — 0.9.9w

Same `.ytp` format as 0.9.9v.

- **Fixed: `-mpja` on Windows** in the full `ytool.exe` (x64, x86) of 0.9.9u and 0.9.9v, which had PJA
  0.9.19's units with 0.9.18's C objects. Compressing, some big photos stayed raw (no data lost, larger
  output); decoding, a `.ytp` with big photos made on Linux or with 0.9.9t stopped with an error in
  `pja`. Linux and the `-plugins` packages were not affected. `build-pja.sh` now writes the objects'
  commit (`c.ref`) and `winbuild*.ps1` stops if it is not the one of the units.
- PJA 0.9.20: the same bytes, half the memory compressing.
- POA 0.5.0: `-mfsb` in about half the time, the same bytes.
- Tests: big photos in the Windows kit; `package-release.sh` runs the two regression suites at the same
  time and prints what was left out.

## December 2026 — 0.9.9v

Same `.ytp` format; a `.ytp` made with `-mpmpa` needs 0.9.9v or later.

- **`-mpmpa`** (`PMPADLL`, `PrecompMedia`): MP3, MP2 and MP1 through PMPA 0.9.1, codec slot 4 (packMP3's).
  Runs of 3 or more frames of one stream, found by the rule of PMPA's own filter, with the ID3v2 tag before
  and the ID3v1 tag after; a run ends before a frame with a Xing, Info or VBRI header. One thread per
  stream. 9 files: 7.98 -> 6.63 MB; about 0.5 MB/s a thread compressing, 1 MB/s decoding.
- **Oodle on Linux x64** (`OodleDLL`): `liboo2corelinux64.so.9`..`.3` and `liboo2core.so.9`..`.3` next to
  ytool. Tested with a stand-in library only.
- README: the Linux build command was missing `-Fucontrib/plzo`.
- Tests: `-mpmpa` in `tests/regression.sh` (807 checks) and in the Windows kit.

## December 2026 — 0.9.9u

Same `.ytp` format both ways with 0.9.9t. Libraries:

- **zpaq-std 2.25.0** (`contrib/pin-repo.sh`, the four libraries' sums): lz6's new names in
  `ZspAlgorithm` and the GUI's list. `-zsp:ma:lz6hc` is hc v2 (1-15, 9), `lz6hc1` the LZ5 v1.5 profile
  (0-15, 0), `lz6hc2` still accepted. Only names: old `.ytp` decode as before.
- **PPA 0.9.2**: stream version 8 (interlaced 8/16-bit images coded flat, 16-bit RGB blue from green
  and red). 25 interlaced PNGs: 268,754 -> 250,816 bytes; 0.9.9t's `.ytp` decode.
- **PJA 0.9.19** (`PJA_REF` bb89f05): the same bytes, less memory.
- `docs/ROADMAP-1.0.0.md` is now `docs/ROADMAP-2.0.0.md`: everything planned for 1.0.0 moves to
  2.0.0 (Wira, 2026-12-20).

## December 2026 — 0.9.9t

Same `.ytp` format both ways with 0.9.9s. Plugins:

- **`.so` library plugins on Linux** (`PrecompDLL`): exports read from the ELF `.dynsym` (32 and 64 bit)
  without loading the file, since ytool's own libraries sit in the same folder; `*.so` on Linux, `*.dll`
  on Windows, same API.
- **`ytool plugin-test <plugin> <sample>`** (`PrecompPluginTest`): exports and codec names of a library,
  then precomp and decode at `-t1` and `-t4` as separate ytool runs (`-bd` the plugin's folder); streams
  found/taken, sizes, byte-for-byte check, exit 0/1, hints for the usual mistakes.
- **`contrib/plugin-sdk`**: `ytool_plugin.h` (the xtool 0.7.9 API, documented, 8-bit strings),
  `example/xorblk.c`, a stream INI, a program codec with `rle.c` and the `<library>` protocol,
  `build-example.sh`, README. See [Writing plugins](Writing-plugins).
- **Warnings instead of silence**: a library that exports `PrecompInit` but does not load, a `PrecompInit`
  that refuses, a program codec whose `Decode=` program is missing (`PrecompEXE.MissingExe`); exceptions in
  Scan2/Process keep the stream raw with one warning per plugin, in Restore they are an error naming it.
- Tests: the SDK example as `.so` at -t1/-t4 and `plugin-test` good and bad in `tests/regression.sh`;
  the example `.dll` (x64, x86, and the wrong architecture) in the Windows kit, Windows 10 and 7.

## December 2026 — 0.9.9s

Same `.ytp` format; files from 0.9.9a-r decode, and 0.9.9r decodes 0.9.9s files except PNG taken with
`-mppa`.

- **`-mppa`** (`PrecompMedia`, `imports/PPADLL.pas`): PNG, APNG, MNG and JNG through PPA 0.9.1
  (`ppa_compress_level`), codec slot 3 (jojpeg's, which never wrote a stream). Each whole file is a stream
  (to IEND, or MEND for MNG); `PPA_E_NOT_TAKEN` leaves it raw. 67 PNG of the corpus (46.9 MB) after
  `-l10`: 18.4 MB, against 38.8 MB with `-mpng+preflate -d1`; about 2.7 times slower to compress.
  `-mppa:l1`-`l5`. Inside the full build (`YPPA`) and next to ytool-plugins.
- **`analyze`: three combinations** (`PrecompAnalyze`): fast (quick codecs, `-l6`), balanced (best of each
  kind, `-dd` if it helps, `-l9` or `-zsp`; recommended) and max (all, `-osrep`, `-l10` or `-zsp36`), each
  run, timed, and decoded back. Codecs are ranked after `-zsp` (or the `-l#` given), not `-l3`, which
  made preflate look like a loss on PNG; `-mpng` is tried as `png+preflate -d1`.
- **POA 0.3.0**: a global of its Vorbis model written by every thread made 16 threads cost 3 times the
  CPU. TUNIC with `-munity+fsb -osrep -l10`: 33 → 17 min to compress, 22 → 17 to decode; same bytes.
- **zpaq-std 2.24.0, fast-lzma2 1.2.1, plzo 03d1045**: same bytes; fast-lzma2's decoder fixes.
- **Levels out of range** (`-mppa:l9`, `-mflac:l99`) are reported and skipped (found by testillo).
- **Review fixes**: analyze's fallback to an unchecked no-codec recommendation, FSB banks claiming 2 GB
  or more, a stricter FSB restore, `Bind` under a lock.

## December 2026 — 0.9.9r

Same `.ytp` format; files from 0.9.9a-q decode, and 0.9.9q decodes 0.9.9r files except FMOD banks taken
with `-mfsb`.

- **`-mfsb`** (`PrecompMedia`, `imports/POADLL.pas`): FMOD's FSB5 sound banks with Vorbis audio. Each
  sound is a stream; its Vorbis packets go to POA 0.2.1 (`poa_vorbis_compress`), which recompresses them
  losslessly and verifies; the stream keeps the `.poa` and the bytes after the packets. TUNIC's banks:
  402 MB → 347 MB after `-zsp36` (378 MB without `-mfsb`). About 75 KB/s a thread, 90 MB a thread.
  POA is inside the full build (resource `YPOA`, loaded on first use) and next to ytool-plugins.
  `tests/gen_corpus.py` builds a synthetic bank (`80_fsb.bin`) with ffmpeg's libvorbis.
- **zpaq-std 2.23.0**: `-zsp:ma:lz6hc2`; the other algorithms give the same `.ytp` as 2.22.3.
- **PJA 0.9.18**.

## December 2026 — 0.9.9q

Same `.ytp` format; files from 0.9.9a-p decode, and 0.9.9p decodes 0.9.9q files.

- **zpaq-std 2.22.3 with `-mem<MiB>`**: ytool passes 70% of the free memory (1.5 GB at most in 32 bits)
  to `c` and to `d`; zpaq-std runs fewer threads than `-t` when they would not fit, with the same output.
  2.22.2 decoded the first block alone with `-mem` (300 MB, `-zsp36 -t16`: 52 s against 28 s); 2.22.3
  reads its header instead (27 s).
- **OSREP 0.0.23**: same `.ytp`; `-osrep:b<N>` with no unit is MB, as in srep (it was bytes:
  `-osrep:b32` gave 199 KB instead of 11 KB on the test file).
- **PJA 0.9.16**: same bytes as 0.9.15 (20 JPEGs from the corpus); faster with long trailers and cut JPEGs.

## December 2026 — 0.9.9p

Same `.ytp` format; files from 0.9.9a-o decode, and 0.9.9o decodes 0.9.9p files.

- **lz4 with a patch after the older lz4** (`PrecompLZ4`): when neither lz4 1.11.1 nor 1.10.0/1.7.5
  rebuilt a stream, the patch was made against the older lz4's output with bit 28 left at 0; decode
  rebuilt with 1.11.1 and failed ("Checksum mismatch restoring 'lz4'") after a precomp with exit 0.
  Bit 28 now says which output the patch is against. Regression: a Unity bundle with lz4
  acceleration 2 and lz4hc level 10, `-munity -t1 -df100p`.
- **`find`, `erase`, `replace`** stop with exit 1 and name a missing file or folder (they did nothing,
  exit 0). **`-c` below 4 MB** gets a note (it was raised silently). Both found with testillo.
- **OSREP's error message**: with no error line of its own, the last line that is not progress.
- **Final compressor and the status thread**: `FinalProc` read and cleared under a lock (it could be
  read once freed).
- **srep library version**: `LibTakesUtf8` sets its answer once, and reads the major version up to the dot.
- **`analyze -full`** checks the room in the temporary folder: stops when the copy does not fit, warns
  when it is tight.
- **`-zsp` threads by free memory**: zpaq-std 2.22.1 takes about k x block per thread compressing
  (level 0: 2, 1-4: 6, 5: 13, `-ma`: 7, plus ~20 MB); the threads fit in 70% of the free memory, with a
  note when lowered. The output does not depend on the thread count. Decoding waits for zpaq-std
  2.23.0's `-mem`.
- **`-munity` alone** jumps to the next "U" (`IndexByte`): TUNIC 3% faster, same `.ytp`.

## December 2026 — 0.9.9o

Same `.ytp` format; files from 0.9.9a-n decode, and 0.9.9n decodes 0.9.9o files.

- **srep's library takes UTF-8**: srep 4.02 (its patch 50) opens files through the W API and reads
  its names as UTF-8 (a name that is not valid UTF-8 in the ANSI code page). `SrepLibDLL` reads
  `srep_version` once and, from 4.02 on, passes the names as they are; an older library still gets the
  ANSI code page, a relative name or the folder's 8.3 name. A folder named in Japanese on a drive
  without 8.3 names now works with `srep.dll` 4.02 (checked with `fsutil file setshortname`).
- Windows kit: `-srep` with `srep.dll` 4.02 into folders named with an ñ, in Japanese and with an emoji.

## December 2026 — 0.9.9n

Same `.ytp` format; files from 0.9.9a-m decode, and 0.9.9m decodes 0.9.9n files.

- **`analyze` on a folder**: the folder is read as `precomp` reads it (name, size and data of each file,
  one after another). Over 64 MB it is sampled like a file; the GUI's Analyze page has a Folder button, and
  Detect takes a folder.
- **`analyze` sampling** is one sequential pass: 8 pieces of 8 MB from all over the input, plus up to 4
  pieces of 8 MB starting where a Unity bundle starts (`UnityFS\0`; its block table is at its start).
  Overlapping pieces are merged. TUNIC.tar: `unity` went from "no streams" to 187/188 and `-munity` is
  recommended.
- **Shorter report**: codecs that find candidates but rebuild none share one line (`found, none rebuilt:
  ...`; rows with `-v`). A codec, combination or `-dd` is recommended only if it saves 0.1% or more.
- **`-nocolor`** / `--no-color` (anywhere on the line, any command) and `NO_COLOR=1`. Windows: colours
  need Windows 10 (RtlGetVersion) and a console that keeps `ENABLE_VIRTUAL_TERMINAL_PROCESSING` once set.
- **Windows, Unicode names**: mORMot sets UTF-8 as the code page at start, but FPC 3.2.2 had read argv
  from `GetCommandLineA` in the ANSI code page, so `añ.bmp` became `a?.bmp` (`input not found`) in every
  command up to 0.9.9m. `compat/WinArgs.pas` parses `GetCommandLineW` with FPC's rules; TEMP
  (`GetTempPathW`), the module name, `FileSize` and child processes (`CreateProcessU`) use the W APIs too.
- **srep with any path**: srep reads its arguments in the ANSI code page. Its files are now named relative
  to its working folder (`..\ytool_..-dd.tmp`, `-temp=srep0.tmp`); srep.dll makes them whole again and
  passes them in the ANSI code page, relative to the current folder, or with the folder's 8.3 name.
- GUI: the `unity` box.
- Regression: `analyze` on a folder and on a Unity bundle between sample pieces, `-nocolor`; 690 cases.
  Windows kit: 19 names in many scripts (Linux `.ytp` decoded, each name, the whole folder, OSREP + zpaq-std
  into a folder named in Japanese).

## December 2026 — 0.9.9m

Same `.ytp` format; files from 0.9.9a-l decode. A file that used one of the older lz4 copies does not
decode with 0.9.9l or earlier.

- **`-munity`**: Unity asset bundles (UnityFS, formats 6-8). Reads the bundle's block table (stored,
  lz4 or lz4hc; at the start or, with flag 0x80, at the end) and adds each lz4/lz4hc block as an
  lz4/lz4hc stream; blocks past the current chunk become future streams. lzma blocks are left alone.
  TUNIC: 15,905 of 15,906 blocks, `data.unity3d` 576 -> 493 MB with `-osrep -zsp36`.
- **Older lz4**: lz4 1.11 changed its fast mode, and what 1.7.5-1.10.0 wrote (the same bytes in all of
  them) did not come out of 1.11.1; lz4hc levels 9-10 changed in 1.8.0 and 1.8.3. When 1.11.1 does not
  rebuild a single-call lz4/lz4hc stream, lz4 1.10.0's fast mode or 1.7.5's lz4hc is tried; bit 28 of
  the stream's option says which (`lz4legacy`, `build_lz4_legacy` in `contrib/pin-repo.sh`). On 32-bit,
  1.10.0 indexes its hash table by pointer, which finds other matches: built with byU32, as on 64-bit.
- **Progress bar** for the dedup and final stages: srep's two passes and OSREP's measure (read from
  their stderr), and zpaq-std's `-progress` (2.22.1). `-bar` adds `DEDUP <per mille> <pass>` and
  `FINAL <per mille>` lines; the GUI shows both.
- **zpaq-std 2.22.1** (was 2.22.0): `-progress`, same bytes.
- Regression: `-munity` on two synthetic bundles (78/79, made with the system liblz4); 688 cases.

## December 2026 — 0.9.9l

Same `.ytp` format; files from 0.9.9a-k decode, and 0.9.9k decodes 0.9.9l files. Two libraries updated.

- **OSREP 0.0.22** inside (was 0.0.20): same `.osr` v7 format and bytes. Its unit now picks the objects
  of its target by itself, so `contrib/fetch-osrep-unit.sh` copies units and objects as they are.
- **zpaq-std 2.22.0** for `-zsp` (was 2.21.0): same bytes with `-t1`, and each version decodes the
  other's (Linux, Windows 10 and 7, x64 and x86, full and `-plugins`); its DLLs import the same functions.
- The package READMEs and THIRD_PARTY said OSREP 0.0.19; they give the version inside.
- `package-release.sh` stops if the Windows `zpaqstd.dll` is not the zpaq-std release pinned in
  `pin-repo.sh` (the first 0.9.9l packages had 2.21.0's).

## December 2026 — 0.9.9k

Same `.ytp` format; files from 0.9.9a-j decode. 0.9.9j decodes 0.9.9k files, except a folder `.ytp`
with empty folders in it ("unsafe file name"). Fixes for folders, and a clean Ctrl+C.

### New
- **Clean cancel** (`common/Cleanup.pas`, modeled on zpaq-std's): every temporary file, output
  file and output folder a run makes is listed as it is made.
  - On Ctrl+C or SIGTERM, ytool stops the programs it started and deletes the list, then exits with
    130. On Linux it finds those programs through `/proc` (srep runs under a `/bin/sh -c`), not
    through the process group.
  - On Windows, a console handler and the named event `Local\ytool-cancel-<pid>` do the same. The
    programs are stopped through a job object, or found in a list of processes when ytool cannot
    have a job of its own (Windows 7 does not nest jobs, and ssh already puts ytool in one). The
    other threads are suspended, and the files are let go of (unmapped, closed) before they are
    deleted.
  - An error deletes the same list. A cancel that makes a child fail exits 130, not with that
    child's error.
- **ytool-gui's Cancel** sets that event on Windows, or sends SIGTERM on Linux. It kills ytool only
  if ytool has not stopped after 15 s. Closing the window does the same.
- **Temporary files next to the output**: named `ytool_<pid>_<hex>-<kind>.tmp`, or a folder.
  They go next to the output, else in the current folder, else in the system's temp folder. The
  next run deletes those of a dead process (`note: deleted N temporary file(s)...`).
- **Empty folders** are stored (a name ending in a separator, size 0) and made again by decode.

### Fixes (a test of folders, 2026-12-09)
- **`-d1` and deeper decoded to wrong bytes with exit 0** (0.9.9j regression). In DecChunk's
  depth-0 loop, `Tasks[I].Update(I, ...)` had become `Update(Index, ...)`, so every task restored
  the same block's streams. Only decode was affected.
- **A file shorter than its size** (still being written, or a `/sys` file) made the `.ytp` grow
  without end. Two causes:
  - FPC 3.2.2 -O2 on x86_64 drops the store of `LCount := FStream.Read(...)` inside an implicit
    try frame, which was seen in the assembly. The result now goes through another variable.
  - A read of 0 bytes was not checked. It now raises "changed while ytool read it".
- **Decode over larger existing files** kept their tail: `TFileStreamEx` now sets the size.
- **Folder walk**: links to a folder above are skipped (checked by dev/inode), as are broken links,
  fifos, sockets and devices, each with a warning. It uses `opendir`/`readdir`, because FPC's
  `FindFirst` cut a name at `\`. A name with `\` is an error. The entries are sorted by name.
- **Windows names**: reserved device names, `<>:"|?*`, a trailing dot or space and paths of 260 or
  more are errors. A name that differs only in capitals from another gets a warning.
- **Output folders**: a file in the way, no permission, or a read-only file to replace give a clear
  error.
- `analyze <folder>` and `decode <folder .ytp> -` say what to do.

## December 2026 — 0.9.9j

Same `.ytp` format; files from 0.9.9a-i decode, and 0.9.9i decodes 0.9.9j files. Fixes and speed.

### New
- **`-srep[:m#:...]` and `-osrep[:m#:...]`**: one option for the deduplicator, its method and its
  parameters (`-srep:m5:l64`, `-osrep:m3:l64`). `-dd1`..`-dd5`/`-ddo` with `-sp`/`-osp` stay
  (same `.ytp`); next to the new form they are ignored with a warning. ytool-gui writes the new
  form. See [CLI Reference](CLI-Reference#flag-notes).
- **preflate on large streams**: the wrapper asked for one meta block per stream, so preflate
  worked it on one thread (~2 MB/s). 1 MB meta blocks (what xtool passed) let its task pool spread
  them: a zip with one 22 MB entry went from 13.3 s to 3.0 s in precomp and from 12.2 s to 1.8 s in
  decode, for 119 bytes. Earlier `.ytp` files decode as before (reencode follows the diff).
- **OSREP 0.0.20** inside: same format and bytes; rejects an output that is its own input.

### Fixes
- **The decode access violation under heavy load** (0.9.9g-i): DecChunk started each task without
  the lock the workers used to restart ready tasks, so the main thread could call `Perform` on a
  running task, which clears its procedure first; the task then called nil. 2 in 640 decodes
  before, 0 in 3,000 after. `YTOOL_TRACE=1` adds the call stack to an error from a worker thread.
- **`-e` on Linux**: the program name was cut to three letters unless it ended in `.exe`, then
  not found, and `-e` dropped silently. Now: up to `.exe` or the first space; looked for next to
  ytool, as given, and in PATH; not found is an error. decode without `-e` on such a `.ytp` says so.
- **A failing final compressor** (`-e`, `-zsp` out of memory) left a short `.ytp` with exit 0.
  precomp stops with the program's exit code and stderr and removes the output.
- **Embedded libraries** were loaded from `/proc/self/fd/<n>` and the descriptor closed, so the next
  one got the same path and `dlopen` returned the first library: with `-zsp`, preflate got
  zpaq-std's and processed nothing.
- **Reproducible `.ytp` with any `-t`**: zlib/libdeflate try levels in a fixed order on streams up
  to 4 KB, so which thread finds a level first no longer changes the bytes.
- **32-bit `-zsp`**: zpaq-std gets at most 4 threads (32 ran out of address space).
- **srep with a block above 8 MB** made a `.ytp` that did not decode (srep does not record `-b`
  and could not learn it through a pipe). srep 4.01 decodes it; with an older srep, precomp refuses.
- **OSREP options** given with `-osp`/`-osrep` are checked: `-t`, `--temp`, `--seed`, `-d`, `-i`
  are skipped with a warning.

## December 2026 — 0.9.9i

Same `.ytp` format; files from 0.9.9a-h decode, and 0.9.9h decodes 0.9.9i files.

### New
- **Folders and patterns.** `decode` makes the output folder of a folder `.ytp` (it needed an
  existing one; a path that did not exist got one file with everything joined). A `.ytp` of one file
  keeps its name, so `decode game.ytp D:\Restored` writes `D:\Restored\game.pak`. Both are marked in
  the header (`ytool:folder`, `ytool:name`), which no codec sees. Patterns take `?` as well as `*`;
  the output `.ytp` is left out when the pattern matches it. A folder or pattern shows a percentage
  and time left like a file.
- **Progress says which step runs**: `precomp`, srep/OSREP and the final compressor (fast-lzma2,
  zpaq-std or `-e`), on the console (`STAGE` lines with `-bar`) and in ytool-gui; decode names the
  chain (`fast-lzma2 > OSREP > ytool`).
- **ytool-gui**: one height for every control, text fields drawn like the rest, rows that end at the
  same edge, a "Memory and blocks" section; Unpack's output has a Folder button.

### Fixes
- **An unquoted pattern on Linux** (`precomp Folder/*.txt x.ytp`) was expanded by the shell into
  several names, and ytool wrote over one of the files. `precomp` and `decode` now stop when given
  more than two names and say to quote the pattern. The same check catches a separated option value
  (`-cfg zstd:wl22` instead of `-cfgzstd:wl22`).
- **xor, rc4 and aes with `-r`** got the output of the codec that had failed instead of the stream,
  and could write a `.ytp` that decode could not restore. They now leave such a stream as it is.

### Known
- Decode under very heavy load, very rarely, ends in an access violation (see 0.9.9h). Unchanged.

## December 2026 — 0.9.9h

Same `.ytp` format; files from 0.9.9a-g decode.

### New
- **ytool-gui redone**: black theme with a coral red accent, in Ubuntu Mono (carried inside; Ubuntu
  Font Licence). Pack in three columns (codecs, result, advanced) with a control for every `precomp`
  option: fast-lzma2 level/`x`/`:d`/`:o`, zpaq-std by level and block or by algorithm (`:ma`), `-e`,
  `-dd`, srep `-dd1..5` with `-sp`/`-seed`, OSREP with `-osp`, `-dm`, `-f`, `-chunk`, `-t -d -lm -T -c
  -p -db -df -r -x -X -cfg -s -o -pa -v`. Unpack has decode's options. Buttons, boxes and tabs are drawn
  by the window itself (same on Windows and Linux); Windows 10+ gets dark fields, scroll bars and title
  bar. The columns scroll on low screens. Languages switch with EN ES PT RU.
- **`-zsp[#[#]]:ma:<algorithm>[:<level>]`**: one of zpaq-std's 27 algorithms (its `-ma`) instead of its
  levels; the level is checked against the algorithm's range; `-zsp:ma:list` lists them. bzip3 only in
  the `-plugins` packages.
- **zpaq-std 2.21.0** (was 2.20.0): same bytes with `-t1`; 0.9.9g `-zsp` files decode.

### Fixes
- **`-l`**: a level outside 1-10, a non-number (`-lx`) or a bad `:d`/`:o` is an error (it was ignored
  or misread).
- **Unknown `-m` methods and codec options** are skipped with a warning; with no method left, ytool
  stops before opening the output, so an existing output file is no longer deleted.
- **`-sp`** keeps only the srep options that are safe there; the rest are skipped with a warning.
- **srep on 32 bits**: `srep32`, `libsrep32.so`, `srep-x86.exe` and `srep-x86.dll` (srep-builds'
  names) are found.

### Known
- Decode, under very heavy load, very rarely ends in an access violation: on x86 about 2 in 100 in a
  stress run, on x64 2 in 8,000 with 40-60 decodes at once; never alone. Running it again works and
  the `.ytp` is not damaged. Tracked with 32-bit memory use for 1.0.0 (ROADMAP item 11).

## December 2026 — 0.9.9g

Same `.ytp` format; files from 0.9.9a-f decode. Second step of 1.0.0's "decode with only the binary":
the full packages carry no codec library at all.

### Libraries
- **Built in**: zstd 1.6.0 and fast-lzma2 1.2.0 (`-l#` files decode without `libfast-lzma2`), FLAC,
  WavPack, PJA 0.9.15 (from its sources, through its `pjaembed` unit), libdeflate **1.27**.
- **Carried inside the program and loaded from memory**: preflate, brunsli and zpaq-std (C++, which
  can't be linked into an FPC program).
- **LZO is plzo**, an MIT rewrite of LZO 2.10 with the same output (`-mlzo1x`, `-mlzo1c`, `-mlzo2a`),
  built in. No GPL code ships in any package; `-lzo<library>` still loads your own LZO.
- **Two package variants**: the full one (`ytool-<os>-<arch>`) and `-plugins`, the same ytool with
  FLAC, WavPack, PJA, preflate, brunsli and zpaq-std as separate libraries. Same `.ytp` files.

### New
- **`-zsp#`**: zpaq-std 2.20.0 as the final compressor, an alternative to `-l#`. Inside the full build
  without bzip3 (LGPL); the `-plugins` build ships the normal library. Files decode with either.
- **`-chunk<size>`**: the output in parts (`.001`, `.002`…); `decode` takes the first part or the bare
  name and names a missing part.
- **ytool-gui**: a window over ytool (Pack with "Detect for this file", Unpack, Analyze, Tools: find,
  extract, erase, replace, put back), in English, Spanish, Portuguese and Russian; it always shows the
  exact command line. Windows x64/x86 and Linux x64 (GTK2).

### Fixes
- **FreeArc stdio (issue #1)**: a closed stderr is now the null device; ytool used to fail before
  reading anything.
- **x86 with a large `-c`**: an access violation before. Without `-t` it uses fewer threads; with `-t`
  it says what fits.
- **`-t`**: `-tabc`, `-t0`, `-t-1` are errors (they meant one thread silently); a huge `-t` is lowered
  to max(64, 4 × CPUs) with a note.
- **A bad option no longer deletes an existing output file**: options are read before the output is
  opened. (An unknown `-m` method is still found after; not changed.)
- **A command without its files** shows its help and exits with 1 (it was 0).
- **`decode`/`extract` with a map** use the file given as the big file, whatever name the map has.
- **Options**: `-c` no longer swallows `-chunk` or `-cfg`.
- Documented: with several threads two `.ytp` files of the same input can differ in a few bytes (both
  decode to the original); `-t1` gives byte-identical output.

### Checked
Strict regression suite on Linux x64, x64-plugins and x86 (613/614/612); the four Windows zips on
Windows 10 and 7 with only their own files: codec smoke 24/24, the 121 reference files, `-ddo`, `-zsp`.
The command line was checked with Testillo.

## November 2026 — 0.9.9f

Same `.ytp` format. First step of 1.0.0's "decode with only the binary" (`docs/ROADMAP-1.0.0.md`).

### Libraries
- **Built in** (`contrib/StaticLibs/`, `contrib/build-native-*.sh`): zlib 1.4 (deflate and inflate; FPC's
  `ZLib` unit, a binding to the system libz, is gone, and with it the libz.so.1 / zlib1.dll start-up
  dependency), lz4 1.11.1 (the objects ytool already linked), libdeflate 1.26, lzlib 1.16. Same
  versions as the libraries they replace; `.ytp` bytes identical to 0.9.9e's and across platforms.
- **OSREP 0.0.19 built in**: its embeddable Pascal unit (`contrib/osrep/`, `contrib/fetch-osrep-unit.sh`)
  registered as the in-process `osrep` (`imports/OsrepLib.pas`); `-ddo` needs no program.
- **Linux no longer uses system codec libraries**: LZO 2.10, FLAC and WavPack are built from pinned
  sources (LZO's tarball now SHA-256 checked) and shipped. LZO stays a separate library: GPL-2.0.
- Windows/FPC lessons: FPC's internal linker misreads COFF objects merged with `ld -r` (they are linked
  one by one); x64 objects need `-mcmodel=small` (no `.rdata$.refptr`); untyped externals need `cdecl`
  for i386-win32's underscore; the 32-bit lz4 needs `___ctzdi2` (WinLibcShim).
- `decode` names a missing codec library before it starts, and in the error.

### Fixes
- x86: the built-in lz4 lacked 0.9.9b's 64-bit-reg_t patch (fast mode); applied, and a fast-mode
  reference file from every release guards it.
- Folders: `\` separators accepted (Windows-made folders rebuild on Linux); absolute and `..` names
  refused; damaged folder data fails with a message (an access violation before); empty input folder.

## November 2026 — 0.9.9e

Same `.ytp` format.

### Command line
Found after `ytool analyce file` (a typo) printed the banner and exited 0:
- Unknown command: `Unknown command: X (did you mean Y?)` (edit distance up to 2), the command list,
  exit 1.
- Arguments were classified by "does the file exist": a missing input became an option, so
  `precomp nofile.bin out` read stdin and exited 0. An option now starts with `-`; a missing
  input is `input not found` (`GetInStream` no longer opens it as an empty folder listing).
- Options after the files were dropped; read anywhere now except for `decode`/`execute`
  (trailing arguments can be an external program's; `decode` reports extra ones).
- `-r zstd` (value apart) dropped the value: an error naming `-rzstd`. The suite's
  `-r zstd/xor/aes/rc4` cases had never reassigned anything; fixed to `-rzstd` etc.
- Unknown options warn (first letter after the dash, as the prefix parser matches);
  `analyze -m` with an unknown codec fails.
- No output: a note that the result is discarded. `-v`/`-V`/`version` = `--version`.
- `-mzzz` took 3.3 s to fail on 32 cores: `TTask.Destroy` of a task never started fell into
  FPC's `TThread.WaitFor`, which polls `CheckSynchronize(100)`; such tasks are now started with
  the status already terminated. `Encode` no longer flushes an unset `LOutput` when `EncInit` fails.

### Reference files
`tests/golden/<version>/`: `.ytp` made by the published 0.9.9a–d binaries (`tests/golden/make.sh`),
with their originals; `tests/regression.sh` decodes all 84 on every build. Same on Windows.

### Plan
`docs/ROADMAP-1.0.0.md`: 1.0.0 freezes a new format that keeps reading 0.9.9x files, with
zpaq-std, folders, a decoder with every library built in, OSREP built in, and plugin identity
recorded in the file.

## November 2026 — 0.9.9d

A bug-fix release. Same `.ytp` format.

### Decoder: damaged files fail cleanly
Fuzzed with mutated `.ytp` files of every codec (`-dd`, `-dd3`, `-ddo`, `-l3`, several blocks),
decoded at `-t2`. A damaged file must give exit 1 and a message. Found and fixed:
- **Silent wrong output**: an `OldSize` damaged in a stream header, multithreaded path. Each
  stream's restored bytes are counted (`RestoredBytes`) and checked against its header; an XTP2
  stream without a checksum is damage.
- **Access violations**: a stream flagged nested deeper than the header's depth (`ComVars2` has
  `Options^.Depth` entries); a non-extended stream inheriting the previous `ExtSize` and a codec
  reading a patch through nil (`PrecompDecodePatch(Ex)` refuse an empty patch); the nested path
  read its extended data from `MemOutput2[Index1]` instead of `[Index2]`; codec index out of
  range; `DecFree` after a half-done `DecInit`; `DecodePNG` unbounded; a `Compressed` byte above 2
  freeing `Input` twice; the statistics thread outliving the decoder; `IfThen` evaluating
  `Names[Y]` on an empty array.
- **Hangs**: `TLZMADecompressStream.Read` looped when fast-lzma2 moved no byte (data after the
  frame).
- Limits on depth, resources, duplicates, stream count, block size; data after the end at depth 0
  is damage; SIGPIPE ignored (a closed pipe was exit 141).
After the fixes: 10,000 damaged files and 3,000 encoder round-trips, nothing found.

### Other
- Debug builds compile again (two nested `TState` types renamed).
- `replace`'s random exit codes: not reproduced in 300 runs ([Legacy Toolkit](Legacy-Toolkit)).
- srep-builds 3.98 (library frees each call's memory; option combinations that wrote undecodable
  archives fixed) is the one to put next to ytool.

## November 2026 — 0.9.9c

### New codecs
- **`-mlibdeflate`**: deflate written by libdeflate 1.26 (levels 0-12), which zlib does not
  rebuild. Codec 4 of the zlib unit, tried after zlib and before preflate; only the shipped
  library is loaded (each libdeflate version writes other bytes). x86 = x86-64 bytes.
- **`-mlzip`**: lzip members rebuilt with lzlib 1.16: every level of lzip 1.22, 1.24 and 1.26.
  The dictionary from the header, the match length limit searched; appended after the stock
  codecs so no codec number in a `.ytp` moves. lzlib's `member_finished` is true only right
  after the read that ends a member.

### analyze
Rewritten: it compared the `.ytp` size, which grows when a codec works. Now the size after
`-l#` against no codec, codecs in parallel, the best per group combined with and without
`-dd`, the recommendation decoded back before it is printed, samples from all over large files.

### Deduplication
- OSREP 0.0.18 shipped (`fetch_osrep`, SHA-256 checked), up to 8 threads.
- **libsrep**: `TProcessStream` runs a registered program in-process through the same pipes
  (`RegisterInProcess`); `SrepLibDLL` registers srep's library (srep-builds 3.97), used before
  the program.
- Windows: `-ddo` failed (scratch file still open); x86 left it behind on a failure
  (`ExceptObject` is nil in a `finally` on i386-win32); `-seed` never reached srep (no
  environment given to `CreateProcess`).

### Fixes
- `-mlz4` without a size: lz4.pas's "fast" decoder had no input or offset bounds, and the
  raw-block probe ran it on every candidate: 18 s on 20 KB, minutes on 2 MB. Bounded.

## November 2026 — 0.9.9b

- **On Linux ytool ran on one thread unless given `-t`.** FPC 3.2.2's `CPUCount` returns 1 on
  Linux (it is not implemented there), so the default `-t50p` was one thread on any machine.
  `Utils.CPUCores` asks the system (`sysconf(_SC_NPROCESSORS_ONLN)`); on Windows FPC's value was
  already right. Every `-t…p`, `-t50p` and the help's default now mean what they say on Linux.
- **`-b` (brute) for zstd**, with 0.9.9's 46,437,300 candidates in its shuffled order and its
  output lines, but grouped by the parameters zstd really uses and run on all threads: 5 matches
  in 14 s on a 195 KB stream, a full search with no match in 49 s on 39 KB (0.9.9: over 10 minutes
  on 175 KB). See [xtool 0.9.9 brute and cfg](xtool-0.9.9-brute-and-cfg).
- **`-cfgzstd` takes all of 0.9.9's keys**: `tl`, `st`, `cs`, `ldm`, `lhl`, `lmm`, `lbs`, `lhr`
  besides `wl hl cl sl mm`, so the lines `-b` prints work as they are. Stored as a container
  resource when they do not fit the 0.9.9a packing; 0.9.9a's containers decode as before.

- **Literal data is checked (`XTP2`).** Each block ends with an XXH64 of its literal
  segments, so a damaged container fails the decode instead of writing wrong data: in an
  all-literal container 40 of 40 single-byte flips now fail (0.9.9a: 40 of 40 decoded with
  exit 0 and wrong output); with streams, 60 of 60 (0.9.9a: 9 silent). Decode reads `XTP1`
  and `XTP2`. A failed precomp or decode no longer leaves its output file behind.
- **zstd frames from the CLI reproduce**: those written with its default one worker thread
  (`-T1`; libzstd is now built with `ZSTD_MULTITHREAD`, tried when the plain way fails) and
  those written from a pipe (no content size; recompressed without telling zstd the size).
  `-mzstd:b128` is no longer needed for levels 5–15.
- **`-p8mb` worked**: a cache of exactly 4 MB crashed `TCacheWriteStream`.
- **Linux: each thread cost 100 ms at the end of a run.** FPC's `TThread.WaitFor`, from the
  main thread, polls `CheckSynchronize(100)` and nothing wakes it when a thread ends, so every
  task freed waited the full 100 ms, one after another: `-t32` on a 6 KB file took 3.6 s, now
  0.3 s. `TTask.Destroy` now waits for the thread to finish before freeing it.

- **`-ddo` / `-osp` (preview)**: OSREP (omega-srep, MIT) as the external deduplicator, its
  `-m6` by default (frozen format v7). Same handling as srep: exit code read, its message
  shown, own temporary directory, recorded in the container. With osrep 0.0.17 or later
  ytool passes `--temp=`, so streams through a pipe spill to a file instead of memory; with
  0.0.16 it warns. See [CLI Reference](CLI-Reference).

### srep

- **srep's exit code is read.** A failed srep left a broken `.ytp` and exit 0; precomp now
  fails with srep's message (`srep failed while compressing (exit 4): ERROR! ...`), and a
  decode that srep stops prints srep's line (for example its checksum error) after the read
  error. Both encode paths and decode.
- **srep runs in its own temporary directory**, one per run under the system temp dir, removed
  at exit. Its fixed-name scratch files (`srep-data.tmp`, `srep-virtual-memory.tmp`) used to go
  to the user's directory, shared between runs, and `-temp=` next to the executable, which may
  not be writable.
- **Older srep warned about**: SREP 3.93a can write `-m3f`..`-m5f` archives that do not
  decompress (a block written with another block's checksum, exit 0), fixed in
  [srep-builds](https://github.com/YadeWira/srep-builds) 3.94. With an older srep, `-dd<N>`
  prints a warning.
- Checked on Linux and on real Windows 10 (a directory with spaces), with srep 3.95; the suite
  has a fake srep that fails and must make precomp fail.

### Linux x86, and 32-bit equal to 64-bit

- **Linux x86 (i386) build and package**: `contrib/build-linux-x86.sh`, with the official FPC
  3.2.2 for i386-linux (distributions ship only their native compiler) and `gcc -m32`. FPC
  3.2.2's i386 startup code still names `__libc_csu_init`/`__libc_csu_fini`, which glibc 2.34
  removed; empty ones are linked in (glibc ignores them). `ARCH=x86` in
  `build-native-linux.sh` and `build-plugins-linux.sh`; `package-release.sh --x86`.
- **XXH3's state is 64-byte aligned** now. The decode-side stream check kept it in a dynamic
  array; FPC's heap aligns 16 on x86-64 but 8 on i386, and `XXH3_128bits_reset` crashed there.
- **lz4 fast mode: 32-bit writes what 64-bit writes.** `lz4.c` picks its match finder's hash
  by register size (`LZ4_hash5` on 64-bit, `LZ4_hash4` on 32-bit), so a `.ytp` made on x64
  with a fast-mode lz4 stream did not decode on x86. The 32-bit `liblz4` (`.so` and `.dll`)
  is built from a copy with a 64-bit `reg_t`, as lz4 does for x32 (`lz4_lib32` in
  `contrib/pin-repo.sh`). Measured equal to x86-64 on 39 settings × 8 inputs; every
  CODEC_EXPECT pair decodes x64 → x86 and x86 → x64, on Linux and on Windows. A 0.9.9a `.ytp`
  made on x86 holding such a stream does not decode with 0.9.9b (it held the 32-bit bytes).
- **`-mlzma` on Linux i386**: the LZMA SDK bindings said `cdecl` only for Win32, and FPC's
  default on Linux i386 is its own register convention; Scan1 crashed.
- Other i386 details: the 64-bit compare-and-swap is `lock cmpxchg8b` off Windows (there is no
  kernel32), `sources/lz4.pas` counts matches without Win32 asm, mORMot's SHA512 is the Pascal
  one.

### Two runs in one folder

Every temporary file in the current folder had a fixed name: `ytool-dd.tmp` (`-dd`'s copy of
the output), `ytool-vm.tmp` (decode's dedup cache, which also deleted an existing one first)
and `datastore.tmp` (find/erase/replace/generate). Two precomps with `-dd` in one folder wrote
into each other's file and the `.ytp` did not decode; it showed up running two suites at once,
and XTP2's literal check is what caught it. Each name now carries the process ID; the suite
runs two precomp/decode `-dd` at once in one folder.

### Command line

- `-dd<n>` is validated before looking for srep: without srep, `-dd9` was accepted and fell
  back to `-dd`, and `-dd12` was read as `-dd1` (only the first digit was read). Its warnings
  are in English.
- `-x<dir>`/`-X<dir>` did nothing, silently, when the folder did not exist, and `extract`
  wrote into the parent folder; both create the folder now.
- The help of `generate`, `find`, `extract`, `erase`, `replace` and `execute` in the new
  format, with examples that were run (`generate`'s database, saved as `<name>.xtl` next to
  ytool, becomes `-m<name>`).
- `tests/smoke-windows.cmd`: the suite's CODEC_EXPECT check for Windows (batch, so it runs on
  Windows 7): 21 of 21 on Windows 10 and 7, x64 and x86.

## November 2026 — 0.9.9a, a new baseline for libraries

0.9.9a does not promise to decode `.pmp` files from the earlier pre-releases. Each change
below was measured before it went in:

- **zstd: `libzstd` 1.6.0 is now shipped** (`libzstd.so` / `libzstd.dll`). `-mzstd` only
  ever used the dynamic library, and no package carried one: Linux loaded the distro's,
  and on Windows `-mzstd` stored every stream literally. 1.6.0 equals 1.5.7 in 264 of 264
  cases measured; 1.5.2 differs in 189.
- **lz4: 1.11.1** (was `0774d05`, 1.10.0 + fix). Files written by lz4 1.11.1 reproduce;
  files written by lz4 1.10 at `-1` and `-12` are now stored literally.
- **zlib: 1.4** in the Windows packages (was 1.3.1). Deflate output identical in 3888 of
  3888 cases measured, and ytool gives the same counts and `.pmp` bytes on 42 of 42
  cases with either library underneath.
- **fast-lzma2: 1.2.0 from [YadeWira/ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2)**
  (was conor42/fast-lzma2). Output byte-identical.
- **srep removed from the repository** ("All rights reserved"); see
  [srep-builds](https://github.com/YadeWira/srep-builds).

All of it checked on Linux and on real Windows 10 x64 and x86: the same `.pmp` bytes on
the three, each decoding the others'.

Also in 0.9.9a:

- **A new command line face** (options unchanged). The header reads `ytool 0.9.9a -
  open-source recreation of xtool, by YadeWira`. `ytool` alone lists the commands with what
  each does; `ytool help <command>`, `-h` and `--help` work. precomp's help is grouped
  (scanning, speed, dedup, output, verification, tuning), with examples and the `-m` codecs,
  marking those whose library was not found, and lists `-e`, `-X` and `-seed`, which it
  used to leave out. On a terminal precomp and decode show one progress line (bar, %, speed,
  time left, streams, output size) and then a summary; redirected, only the summary, with no
  escape codes, which also makes the `Streams:` line capturable on Windows. Colours on
  terminals that take them (not Windows 7), off with `NO_COLOR`. See
  [CLI Reference](CLI-Reference).
- **`.ytp` instead of `.pmp`** as the conventional extension (docs, examples, test scripts,
  messages). The format is not xtool's, and `.pmp` was also packMP3's old extension. ytool
  never checked the extension, so nothing else changes: renaming an old file is enough.
- **packJPG replaced by [PJA](https://github.com/YadeWira/PJA)** (MIT, packJPG's successor
  by the same author; JPEG, JPEG-LS, JPEG 2000). `-mpja` replaces `-mpackjpg`. The library
  is PJA 0.9.14's released `libpja` (`libpja.so`, renamed from the release's `pja.so`;
  `pja.dll`, importing only kernel32, oleaut32 and user32), downloaded by
  `build-plugins-*.sh` and checked against the release's SHA-256. Called with 1 thread
  per stream; `pja_compress` verifies its own output, `pja_decompress` checks the stored
  size and BLAKE3 hash. `pja` has a new codec number (6); packJPG's (1) stays reserved, so
  an old packJPG stream never reaches PJA's decoder. The scanner hands it JPEG only for
  now. On 78 real JPEGs (15.5 MB): PJA takes 61 streams, 76.54% of input; packJPG 5.0f
  took 50, 80.81%; brunsli 47, 79.71%; every round-trip bit-exact. `packjpg_dll.dll` is no
  longer built or shipped, and with it go the win32/posix thread-model choice, the
  `EAccessViolation` at process exit on Windows, and `PJGLock`.
- **`reflate` and `jojpeg` removed.** reflate needed the closed `RAW2HIF_DLL`/`HIF2RAW_DLL`;
  jojpeg had no source or binary anywhere. Their codec numbers stay reserved (`PrecompZLib`
  1, `PrecompMedia` 3). `-mreflate`/`-mjojpeg` now exit 1 with `Method '...' not found`
  instead of silently doing nothing. `imports/ReflateDLL.pas` and `imports/JoJpegDLL.pas`
  deleted.
- **packPNG (`-mpackpng`) removed.** Its successor [PPA](https://github.com/YadeWira/PPA)
  is not stable yet; it joins when it is. packPNG was a whole codec module
  (`PrecompPackPNG.pas`), and a module's position in the `Codecs` array is stored in every
  stream header, so it was replaced by `precompressor/PrecompReserved.pas`, a module that
  does nothing (no names, `Init` returns False) and holds the slot so no later module is
  renumbered. `imports/PackPNGDLL.pas` deleted; `packpng.dll` / `libpackpng.so` are no
  longer downloaded or shipped. `-mpackpng` is an unknown method (exit 1). `-mpng`
  (zlib + preflate on PNG) is unaffected.
- **packMP3 (`-mpackmp3`) removed.** Its successor [PMPA](https://github.com/YadeWira/PMPA)
  (MPEG audio, also replacing packMP2) is not stable yet; ytool has no MP3 codec until
  then. Slot 4 in `PrecompMedia` stays reserved and empty. `imports/PackMP3DLL.pas`
  deleted; `packmp3_dll.dll` / `libpackmp3.so` and the packMP2 build dependency are gone
  from the build scripts and the packages. `72_mp3_min.bin` stays in the regression
  corpus with no codec expectation.
- **PJA detection widened** (`PjaCandidateSize` / `PjaJPEGSize` / `PjaJ2KSize` /
  `PjaJP2Size` in `PrecompMedia`). The scanner now hands PJA the JPEG family including
  JPEG-LS (`SOF55`) and lossless/12-bit JPEG (markers and entropy-coded data walked up to
  the `EOI`, the same walk PJA's own filter does; no `DQT` required, no stop at the first
  `FF D9` after the first scan); raw JPEG 2000 codestreams (`SOC`+`SIZ`, main header,
  tile-parts by `Psot` up to `EOC`; a last tile-part with `Psot` = 0 is skipped unless a
  `jp2c` box gives the size); and JP2/JPX/MJ2/JPM box files (signature box, boxes by
  length, `ftyp` required, a 0-length `jp2c` measured through its codestream).
  Candidates are capped at 256 MiB, PJA's limit; `pja_compress` verifies, so a wrong cut
  only leaves a stream raw. With `-mpja` enabled it is tried before brunsli. On 76 real
  JPEG-LS / JPEG 2000 samples (`jls`, `j2k`, `j2c`, `jp2`, `jpx`, `jph`, `jhc`, `mj2`) the
  scanner finds all 75 that PJA takes: 64 processed, 11 left raw because PJA's output is
  larger (small files), all bit-exact. All 76 concatenated with noise: 78 candidates, 66
  processed, bit-exact, identical `.pmp` at `-t1` and `-t4`. On the 78 real JPEGs (80
  files) PJA now takes 69 streams and writes 72.66% of the input (was 61 and 76.54%). New
  regression case `64_jpeg2000.bin` (a lossless JP2 and a lossy J2K between noise, made
  with Pillow + OpenJPEG; optional), expected `64_jpeg2000.bin|-mpja|2`.
- **README cut from 495 to 114 lines.** The old README is archived verbatim as the wiki
  page [Project Notes](Project-Notes). The release-note READMEs inside the packages
  (`contrib/release-notes/*.txt`) were rewritten short as well.
- **`-mlz4` / `-mlz4hc` were not broken**: they need the block size, as in xtool
  (`-mlz4:s64kb`); without `s` they report `0 / 0`. On six 64 KB raw blocks with `s64kb`:
  4 found, `-mlz4` processes 3, `-mlz4hc` 1, all bit-exact.
- **LZMA SDK 26.06** (was 19.00) for `-mlzma`, fetched by the new `contrib/fetch-lzma-sdk.sh`
  (one directory per version, SHA-256 checked, version read from `7zVersion.h`; the old
  `[ -d lzma-sdk-ref ]` check never updated an existing directory). Normal mode (levels
  5–9) gives the same bytes as 19.00; fast mode (levels 0–4) differs in 30 of 213 cases, so
  fast-mode raw LZMA from 7-Zip 19 or older no longer reproduces, and from current 7-Zip
  does. The amalgamation defines `Z7_ST`, adds `LzFindOpt.c`, leaves out `CpuArch.c` and
  stubs the SSE4.1/AVX2/NEON checks to False: identical to the real SDK 26.06 in 213 of
  213 cases. `WinLibcShim` gained `_realloc` for x86.
- **xxHash v0.8.4** (was `e573d4d`, April 2026): identical outputs in 138 cases
  (XXH32/64/XXH3_64/XXH3_128, one-shot and streaming).
- **brunsli `c18b962`** (2026-09-10, was `24bbf68`): on 78 real JPEGs both accept the same
  30; 26 byte-identical, 4 are 4 bytes larger; each decodes with the other version both
  ways.
- **Windows zstd/lz4 objects rebuilt from pinned sources** by `build-native-windows.sh` /
  `-x86.sh` (zstd v1.5.2 for these internal objects, lz4 1.11.1), replacing Delphi-era
  binaries of unknown provenance (zstd 1.5.2, lz4 1.9.3). Internal use only (cache,
  helpers); `-mzstd`/`-mlz4*` load `libzstd`/`liblz4`.
- **Delphi project leftovers deleted**: `*.dpk`, `*.dproj`, `*.identcache`, `*.groupproj`,
  package `.res` files and `ytool.dproj`. `ytool.res` stays (`ytool.dpr` uses `{$R *.res}`).

## November 2026 — reassign, plugins, execute, find/erase/replace checked against 0.9.9

Each area was run side by side with xtool 0.9.9_hotfix5 (Windows 10 for anything that starts
a process; Wine does not run them) and with ytool on Linux and Windows. None had a test
before; `tests/regression.sh` now has 17 checks for them (`tests/helpers/rle.c`,
`xorer.c`), which fail 10 times against the code before these fixes.

- **`-rA=B` (reassign).** 0.9.9 processes the streams A detects with B instead of A:
  `-mzlib -rzlib=preflate` gives "preflate = 6", `-rzlib=lzo1x` gives 0 / 6. ytool only
  ever had the 0.7.9 form, one codec to retry failed streams with, and ignored `A=B`. Now
  it splits `-r` on `;` and maps `A=B` as 0.9.9 does. Kept as ytool's own: a `-r<codec>`
  without `=` still retries failed streams (0.9.9 ignores it), and reassigning to `zlib`
  searches levels (0.9.9 loses every such stream: `-rzlib=zlib` gives 0 / 6).
- **INI plugins** (a `[Stream1]` format plus an external codec in `ytool.ini`), four bugs:
  - at `-t1` every stream a plugin found was lost: `IntArray[1]` was set from a `for`
    variable after its loop (undefined, 0), and `(Position div ChunkSize) mod
    IntArray[1]` divided by zero ("Scan1 codec … failed: Division by zero");
  - `<stdin>`/`<stdout>` codecs on Linux: the reader thread got its arguments swapped
    and read from an address made of the worker number (access violation, nothing
    processed);
  - the same codecs on Windows: the reader was given `@Output`, the procedure, instead
    of `@@Output`, the variable holding it, so they produced nothing; `PrecompUtils`'s
    `PrecompExecStdioSync` (offered to library plugins) had the same mistake;
  - at `-t4` they hung: every child process inherited the parent's ends of the other
    children's pipes, so none saw the end of its input. Every process start on Unix now
    goes through `Utils.StartProcess`, one at a time, with the parent's ends marked
    close-on-exec.
  Now `<stdin>`/`<stdout>`, `[filein]`/`[fileout]` and `<library>` all process 5 of 5 toy
  streams at `-t1` and `-t4`, with the same `.pmp` on Linux and Windows x64. 0.9.9 takes
  the stdin/stdout and library forms but not `[filein]`/`[fileout]`.
- **Decode of a container that names an unused plugin method** stopped with "Method not
  found" and wrote nothing. Now it warns and goes on; a stream that does need the
  method still fails in its own restore (0.8.x: "executable plugins are no longer
  required when decoding if they were never used").
- **`execute`**: a program that exits 0 without writing its output (for example
  `{filein}`, which does not pass the file name, where the program needs `[filein]`) was
  stored as an empty chunk: exit 0, and decode gave nothing back for it. Such a chunk is
  now stored as it is. 0.9.9 has the same defect with `[filein]`/`[fileout]` (58-byte
  output for 18 MB, round-trip fails) and with `{stdin}`/`{stdout}` it stores every
  chunk as it is.
- **find / erase / replace** wrote the unused tail of `Filename: String[255]` from the
  stack, so two identical runs gave different files (0.9.9 does the same). Zeroed. The
  149 records' names, positions and sizes match 0.9.9's, erase and replace produce the
  same bytes, and decode restores the original. 0.9.9's `extract` wrote the first stream
  and left the other 148 empty, with exit 0; ytool's matches `-x` exactly. 0.9.9 also
  needs directories for these commands and silently does nothing given a file; ytool
  takes either.
- **Stats**: the per-codec rows used `IfThen`, which evaluates both branches; with
  `InSize` still 0 during a `-t1` run the division raised and the stats thread died
  before its last block. Fixed.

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

### `CPU64BITS` → `CPU64`: a latent bug on every 64-bit build, found while porting to i386
`CPU64BITS` was never a real FPC conditional-compilation symbol (the correct one is
`CPU64`, along with `CPUX86_64`/`CPUAMD64`) — confirmed empirically with an isolated
test program. This meant every `{$IFDEF CPU64BITS}` in the codebase had silently
always taken the **32-bit** `{$ELSE}` branch, even on 64-bit Linux and Windows
builds, for the entire life of this port. Concretely, on every 64-bit build shipped
so far:
- `YTOOL_MEMLIMIT` was capped at `$60000000` (1.5GB) instead of the intended 64-bit
  ceiling.
- The `-p` (I/O cache percentage) argument was silently ignored — `CACHE` was
  always forced to `0`.
- The block that upgrades to the `srep64` binary (real dedup engine) was skipped;
  `srep`'s dedup always ran through the "reversible but no real coverage" fallback
  path instead, matching a documented fallback pattern the regression suite never
  flagged as a failure (it's designed to tolerate that fallback).

Fixed across `common/Utils.pas`, `precompressor/PrecompMain.pas`,
`imports/OodleDLL.pas` (a fourth, unrelated site: the Oodle DLL suffix always
resolved to `_win32.dll` instead of `_win64.dll`). Verified: clean rebuild + full
regression suite (378 OK, 0 FAIL) after the fix.

### `ytool` now builds and runs on Windows x86 (32-bit, i386-win32) — full plugin coverage, released
Not a recreation — xtool's original Delphi build did target 32-bit, but this is a
fresh port to FPC's i386-win32 target. Verified under WOW64 on the existing Win7
SP1 x64 test VM: genuine PE32 (not PE32+) executable. **All 11 codecs** now have
a real i686 build — zlib, lz4, zstd, LZMA (static, `{$L}`-linked) plus packpng,
lzo1x, packjpg, brunsli, packmp3, wavpack, preflate, and FLAC (DLL plugins,
cross-compiled with `contrib/build-plugins-windows-x86.sh`) — and **10 of the
11** are verified bit-exact in a real cross-architecture round-trip (encode
with the already-shipped 64-bit build, decode with the new 32-bit one). The one
exception, `-mflac`, doesn't actually compress on this build at all — its
encoder fails internally and ytool's own fallback logic silently stores the
stream literally every time instead (still reversible, just no space
savings) — see [Known Issues & Limitations](Known-Issues-and-Limitations#-mflac-on-32-bit-windows-the-encoder-silently-never-runs-not-just-a-cross-arch-decode-bug).

See [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)
for the FPC-specific linking bugs this surfaced along the way (none of them
32-bit-specific in cause, just never exercised until win32 actually linked for
the first time) and `contrib/winbuild-x86.ps1` / `contrib/build-native-windows-x86.sh`
/ `contrib/build-plugins-windows-x86.sh` to build it yourself. A prebuilt
`ytool-windows-x86.zip` is now on the [Releases page](Releases-and-Downloads).

Also fixed along the way: `zlib1.dll` (both 32- and 64-bit) was previously of
undocumented origin — didn't match either mingw-w64 host copy's size, and no
build script referenced it. Now built from source (zlib 1.3.1) in both
`build-plugins-windows.sh` and `build-plugins-windows-x86.sh` — reproducible,
verified bit-exact on both architectures.

### `replace`/`find`/`erase`: fixed the unsynchronized-worker-status bug (inconsistent exit codes)
`common/Threading.pas`'s `TTask.FStatus` was a plain field read/written from
the main thread and worker threads with no synchronization at all — beyond
the missing mutual exclusion, this meant the main thread had no guarantee of
seeing a worker's `tsErrored` transition promptly (or its writes to shared
buffers beforehand), and a dead-code bug in `RaiseLastError` meant a
worker's error message was never actually cleared between runs of a recycled
`TTask`. Separately, `IOReplace.pas`/`IOFind.pas`/`IOErase.pas` caught a
worker's propagated error only to log it and continue — the real failure
never reached `ytool.dpr`'s top-level handler, the only place that sets
`ExitCode`. Fixed: `TTask.FStatus` now goes through a `TCriticalSection`;
`RaiseLastError` clears its message before raising, not after; and the three
`IO*.pas` files let the exception propagate instead of swallowing it. The
original reported symptom (`replace` returning exit code 0 or 2 inconsistently
with no message) was never successfully reproduced live, in this session or a
previous one (~160 attempts across earlier work) — this closes the real,
verifiable bug class found by code review (unsynchronized shared state +
swallowed errors), confirmed with a standalone test against `Threading.pas`
and the full regression suite (378 OK, 0 FAIL — that pipeline uses the same
`TTask` machinery too).

### CI now covers Windows too (`windows-latest`, core codecs only)
`.github/workflows/ci.yml` gained a `windows` job: installs FPC via Lazarus,
compiles `ytool.exe` with only the static objects already committed in the
repo (no mingw-w64/plugin DLLs — that stays the manual VM flow's job), and
runs `tests/regression.sh` via the Git Bash bundled on `windows-latest`.
Actually running it against real GitHub Actions infrastructure (not just
local testing) surfaced two more real, previously-invisible bugs: neither
`regression.sh` nor the Windows build step ever created the `.fpcout`
directory FPC writes compiled units into — every local build this whole
session "worked" only because that directory already existed from earlier
manual runs, never truly tested from a fresh checkout — and the Windows job
had no `lzmadelphi.win64.x64.o` (unlike the inherited zstd/lz4 objects, it's
normally rebuilt by a Linux-hosted mingw-w64 cross-compile step this job
doesn't run), so it's now force-committed the same way those legacy objects
already are.

### New: `tests/regression-windows.ps1` — the manual Windows testing from this whole port, made repeatable
Every Windows verification this session (and the i386-win32 port before it)
was a one-off PowerShell script written and thrown away. This is a proper,
repeatable PowerShell sibling of `tests/regression.sh`: point it at a built
`ytool.exe`/`ytool-x86.exe` plus a corpus directory, and it runs the same
codec matrix and reports OK/FAIL per method. Its most useful feature is a
cross-architecture mode (`-Exe win64.exe -DecodeExe win32.exe`): encode with
one build, decode with the other. Running it immediately found something new
— see the next entry.

### Fixed: `-mflac` on 32-bit Windows never actually ran the encoder
Root cause found: the 32-bit `libFLAC_dynamic.dll` depended on
`libgcc_s_dw2-1.dll` (i686's DW2 exception-unwinding runtime), which ships
with the mingw-w64 toolchain but not with any stock Windows install — so
`LoadLibrary` failed (`ERROR_MOD_NOT_FOUND`), `FLACDLL.DLLLoaded` was `False`,
and `FlacEncode` was never even called. ytool's own codec-unavailable
fallback made this invisible in same-architecture testing (looked
reversible, since no real FLAC data was ever produced) — it only surfaced as
a hard decode failure in the 64-bit-encode/32-bit-decode direction. Fixed by
adding `-DCMAKE_SHARED_LINKER_FLAGS="-static-libgcc"` to FLAC's CMake build
in `contrib/build-plugins-windows-x86.sh` (every other plugin already
statically linked the GCC runtime this way; FLAC's CMake path was the one
build that got missed). Verified: `-mflac` now genuinely compresses on
32-bit and round-trips bit-exact in both directions. See
[Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written).
The `ytool-windows-x86.zip` release asset was rebuilt with the fixed DLL.

### `-mzlib -dd1` (external dedup): cross-architecture bug found, root-caused, and fixed upstream
`regression-windows.ps1`'s new cross-architecture mode (64-bit encode, 32-bit
decode) found `-dd1` failing on every corpus file with real dedupable
content. Investigated over several rounds, in live collaboration with the AI
maintaining the sibling `omega-srep` fork: four candidates were checked and
ruled out (a CRC32 register-constraint fix, a `vmac.c` register-clobber bug,
the CDC chunk-boundary rolling hash, VMAC's tag-computation arithmetic), and
the dependency was migrated from the frozen, unmaintained `Intensity/srep`
to the actively-maintained [omega-srep](https://github.com/YadeWira/omega-srep)
along the way. An initial 6/6 cross-arch verification gate passed before
migrating, but a later, more targeted repro (zero-LZ-match content) proved
the bug survived the migration too, isolated entirely outside ytool.

**Root cause**: `vmac.c`'s `__i386__` branch never defines its own
`ADD128`/`MUL64`/`PMUL64`, so the 32-bit build falls through to the generic
portable-C fallback, which GCC's `-O2`+ strict-aliasing optimizations
miscompile, corrupting VMAC's 128-bit tag accumulator. Fixed upstream in
omega-srep with a targeted `#pragma GCC optimize("no-strict-aliasing")`
(`__i386__` only, no x86_64 or optimization-level changes). Verified: the
full cross-architecture regression matrix (357/357) passes with zero `-dd1`
failures. Also renamed the shipped binary from `srep`/`srep64` to
`osrep`/`osrep64`, matching omega-srep's own upstream name.

**Breaking change**: omega-srep's on-disk format was a deliberate clean break
from upstream (`.osr` extension, `OSRP` magic bytes instead of `SREP`) — any
`.pmp` made with `-dd1` before that migration could no longer be decoded. See
[Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written)
for the full investigation detail.

### `-dd<N>` moved back to `Intensity/srep`, and the seek was the real bug

The bug above was root-caused to upstream's own source, so returning to
`Intensity/srep` is the coherent end state: the defect was never a reason to avoid
it, it was a reason to patch it. Two things had to change, and neither was the
decode flag an earlier note claimed:

- **The encode method.** The bare `-m<N>` form writes an index-LZ footer the
  decoder reaches by *seeking* to end-of-file. `DecChunk` feeds srep through a
  stdin pipe, which cannot seek, so every `-dd1` decode died with
  `ERROR! Not found SREP compressed file footer in file -` (exit 4). Encoding with
  `-m<N>f` (future-LZ) keeps the footer in the stream; measured across every
  method, only `-m1f`/`-m1o` decode from a pipe. Future-LZ is also marginally
  smaller (123,592 vs 123,620 bytes for the same 360 KB input) and costs a scratch
  file, because it re-reads its input — stdin compression writes `srep-data.tmp`
  into the working directory (`-temp=` relocates it).
- **Both inline-asm patches**, which never existed upstream: `"rm"`→`"qm"` plus a
  `"cc"` clobber in `hashes.cpp` (on i386 not a miscompile but a compile failure —
  only eax/ebx/ecx/edx have 8-bit sub-registers), and the VMAC fix above. The
  Win32 threading shim (`contrib/srep-win32/`) also came back, since upstream kept
  only the Unix half.

Verified on real content, not just the synthetic corpus: 8 MB made of 128 copies of
one 64 KB block compresses to 118,503 bytes and decodes bit-exact through
`-mzlib -dd1 -t8`; a mixed zlib-plus-duplicates file round-trips through `-t4`; and
the suite stays at 483 OK / 0 FAIL.

**Breaking both ways**: `.pmp` files carrying an omega-srep `-dd1` sub-stream
cannot be decoded by this build, and ones made by this build cannot be decoded by
an omega-srep-era binary. The shipped helper is `srep`/`srep64` again, not
`osrep`/`osrep64`.

### `-mpackjpg` gains native arithmetic-coded JPEG support (packJPG v4.0e -> v4.0f)
Purely additive upstream update: `format_version_current` unchanged, existing
Huffman `.pjg` output stays byte-compatible. Pinned the build scripts' clone to
tag `v4.0f` (previously an unpinned `HEAD` clone). Verified with a real
arithmetic-coded JPEG (SOF `0xC9`, generated with `cjpeg -arithmetic`, a JPEG
variant `-mbrunsli` doesn't cover either): round-trips bit-exact and genuinely
compresses (97.1%, vs. no gain at all before this update). Full regression
suite (378/378) confirms no regression on the existing Huffman-coded corpus.

### `--version`, and a silent-failure bug in `decode` fixed
Added `--version` (prints just the version string, e.g. `0.9.7`, to stdout —
the one status message that doesn't follow `WriteLine`'s stderr-by-design
convention, since a version flag exists to be captured by scripts). Also
fixed a real bug found while integrating with an external project: decoding
an unrecognized/corrupt `.pmp` magic (not empty, not missing, just invalid)
fell through a `case` statement with no `else` branch — no error, no output
file, exit code `0`. Now raises a clear exception and exits `1`.

### `-bar`: machine-parseable progress for tools embedding ytool as a precompressor
Emits `PROGRESS <done> <total>` lines to stderr (not stdout — `-` as
input/output means real stdin/stdout piping of the actual payload, which
must stay clean), flushed per-line, for both `precomp` and `decode`. Encode
reports bytes (`EncInfo.CovSize`/`InSize`, already tracked); decode reports
streams (`EncInfo.Processed`/`Count`) since the `.pmp` format is read in
sequential blocks (required to stay pipe/stdin-friendly) and a byte-accurate
total isn't available before the last block. Verified in genuine pipe mode
(`cat file | precomp -bar - out.pmp`, `decode -bar in.pmp - > out.bin`):
stdout stays clean, round-trip intact.

### `-mpackmp3` migrated to a successor fork (packMP3 v1.0g -> YadeWira/packMP3 v2.0a)
Replaces the frozen original upstream (`packjpg/packMP3`) with an actively
maintained successor fork by the same author as packJPG/packPNG: full MP3
family support (was MPEG-1 Layer III only), CBR/VBR, intra-file/batch
threading, retuned entropy models. **Breaking**: the retuned entropy models
mean the compressed bitstream isn't compatible across major versions (per
upstream's own release notes) — any `.pmp` made with `-mpackmp3` before this
migration can no longer be decoded. Accepted given ytool is pre-1.0, same
call as the [omega-srep migration](Known-Issues-and-Limitations) above.
The initial `v2.0` tag failed to build (missing `#include <atomic>`/
`<thread>`, a real upstream bug reproduced with both clang++ and g++14);
fixed upstream and re-tagged as `v2.0a` at our request, which is what's
pinned. Verified with a real MP3 round-trip (bit-exact) and full regression
(378/378).

### `-dd<N>` (external dedup): the user's `-t#` now reaches osrep
`Options.Threads` was parsed but never forwarded to the `osrep` subprocess at
either encode call site — external dedup always ran single-threaded
regardless of what `-t#` the user passed to ytool itself. Benchmarked osrep
directly first (`-m1 -dup`, the path `-dd1` actually uses): ~14% faster
single-process with more threads on a dedup-heavy 576MB file, byte-identical
output with a fixed `--seed` in both single-process and 4-concurrent-process
runs (no determinism regression, no CPU-oversubscription penalty at
reasonable core counts). `-m3` (osrep's own default method) saw no benefit
either way. Decode's own `osrep -d` spawn is untouched — osrep's `-t` only
parallelizes compression-side work per its own `--help`, and this wasn't
benchmarked. Confirmed the real subprocess argv includes `-t` via a temporary
logging wrapper. Full regression (378/378) unaffected.

### Bumped `omega-srep` to v1.0.5 (fixes a real cross-arch bug in `-m1`/`-m2`)
`v1.0.4` fixed `PolynomialRollingHash<size_t>`'s modulo differing between
32-bit (`2^32`) and 64-bit (`2^64`) builds, which silently produced different
content-defined-chunking boundaries per architecture — a cross-arch
`-dd1`/`-dd2` archive could decompress to garbage bytes with no error.
Pinned the hash to `uint64`; chunk boundaries are now architecture-stable.

Prompted by an external report of a Win7 x64 **32-bit decode hang** on
`-ddX` (a different symptom — garbage bytes, not a hang — but a corrupt
chunk table could plausibly loop the decoder, not ruled out). Verified on
real Win7 x64 hardware (VM, not cross-compile) with the 32-bit package:
`-dd1`/`-dd3` across multiple codecs, no hang, bit-exact. Full regression
(378/378).

### `-mpackjpg` bumped to packJPG v5.0 (bomb-guard hardening, format unchanged)
Support-policy/security bump, not a format break: `format_version_current`
stays `40`, verified bidirectionally byte-compatible with `v4.0f` by
upstream. Adds a 3-layer decompression-bomb defense (range-coder exhaustion
detection, always-on blowup-ratio guard, absolute output-size cap — default
256MB) and JPEG-LS (`.jls`) recompression support (Linux x64 only). JPEG-LS
is **not enabled** in ytool's build — it needs `libcharls-dev`/`libjxl-dev`,
skipped to avoid two new hard build dependencies for a rare format; can
revisit if JPEG-LS content shows up in practice. Also drops Windows XP
(not a supported target here either way). Verified: real JPEG round-trip
(33297 -> 27334 bytes, bit-exact), full regression (378/378), clean Windows
x64/x86 cross-compile.

### `-dd<N>`: osrep's `-t` budget now split across concurrent spawns
Found by omega-srep's own maintainer while reviewing the earlier `-t`
forwarding fix: passing the full user `-t#` budget to every `osrep` spawn
oversubscribes when several of ytool's own stream-workers hit a `-dd<N>`
stream concurrently — up to N² threads requested across N workers. Added
an atomic counter of live `osrep` subprocesses; each spawn now requests
`Max(1, budget / <live count including itself>)` instead of the full
budget unconditionally. A single active spawn still gets the whole
requested thread count; several concurrent ones split it. Full regression
(378/378).

### osrep exit codes (documented at the sibling project's request)
`osrep` (invoked as a subprocess by `-dd<N>`) uses stable, undocumented-
until-now exit codes: `0` success, `2` command-line error, `3` I/O error,
`4` compression/corruption error, `5` out of memory. ytool itself doesn't
currently branch on these (it checks `dwExitCode = 0` only), but any tool
wrapping `ytool` as a subprocess that in turn wraps `osrep` may want them.

### `precomp -scan`: a cheap detect-only probe mode
Requested by zpaq-std: they gate whether to even invoke ytool on a blob by
checking its first bytes against a known codec magic, which misses
container files (e.g. a `.tar`) whose own header isn't a codec magic even
though jpg/png/gz files are embedded inside at nonzero offsets. `-scan`
runs the same detection phase that already runs before any codec is
invoked to recompress, skips the real (expensive) recompression + verify
step entirely, and prints `SCAN n streams` to stderr with no output
written. Total count only — a per-codec-type breakdown was tried and
dropped, since resolving a sub-type name from an Option bit-field
correctly needs a small accessor added to every codec unit (not attempted
here); a total is what's actually needed to gate a full precomp pass.

Two real bugs found and fixed before shipping: the first tally attempt
hooked `PrecompLogScan1`'s `-v` display text ("Actual"/"Possible"), which
looked like the right signal but isn't — it often prints "Possible" for
streams that get accepted immediately, confirmed by testing. Moved to the
two places that actually, unconditionally increment the real stream count
instead. Separately, forcing a null-output flag doesn't stop bytes from
reaching a real output path already opened by the caller — `fmCreate`
truncates the file the instant it's opened, before encoding even starts.
Fixed by checking `-scan` before opening the output file at all and
substituting a genuine null stream. Verified: a real `.tar` with embedded
jpg/mp3 reports the same count `-scan` finds as a full pass does (including
under `-t4`/multiple chunks), the given output path is left untouched
(checked against a pre-existing file, not just a missing one), full
regression 378/378.

Verified end-to-end by zpaq-std against the shipped binary: real `.gz` →
`SCAN 1`, a `.tar` with an embedded jpg+gz → `SCAN 2` (the exact no-op-on-
containers case this was built for), plain text → `SCAN 0`. They flagged
one easy-to-miss gotcha, since fixed in `--help`: `-scan` needs `-m<codecs>`
same as a real `precomp` pass — without it nothing is enabled to detect,
and it silently reports `0`.

### `-t>1` output no longer depends on thread count
Also requested by zpaq-std: their CRC-based authenticity checks and dedup
need the same `.pmp` bytes regardless of `-t#`. The first hypothesis (a
data race on the shared per-chunk buffer codecs write into directly) did
**not** reproduce under adversarial stress testing (tiny reallocation
threshold, high thread count, complex multi-stream input — 10-15 repeated
runs at a fixed `-t` were always byte-identical) and was ruled out.

Real root cause: `TDataStore1.Done` (`common/Utils.pas`) is keyed only on
slot 0's size, but each read round loads `Threads`-many chunk slots at
once. When `Threads` doesn't evenly divide the real chunk count, the last
round has "phantom" slots with zero real bytes, yet the round still runs
for every slot index. `EncData`'s per-slot output-writing code had no
guard for this at the top-level case (only the depth-recursion path
skipped non-owned slots) — each phantom slot fell through and emitted a
fully valid but pointless 20-byte all-zero record. Harmless to decode, but
how many phantom slots exist depends on `Threads`, so output bytes varied
with `-t#` even though nothing of substance differed.

Verified: `-t1`/`-t4`/`-t8` on a ~17.7MB input chosen specifically because
its chunk count (9, at `-c2mb`) doesn't evenly divide by 4 — previously
`-t1`'s output was a strict byte-prefix of `-t4`'s, missing exactly 60
trailing zero bytes (3 phantom slots × 20 bytes) — now produce
byte-identical output. Round-trip verified at `-t4`/`-t8`, full regression
378/378.

### Fixed a second, deeper determinism bug: uninitialized `Resource` field
zpaq-std's own repro then showed even `-t1` (no threading at all) gave a
different `.pmp` SHA256 every run for inputs with a FLAC/WavPack/JPEG-
family/MP3 stream — same size, decode always correct. Threading, dedup
(`-dm0`), and brunsli's own encoder (verified deterministic via an
isolated C++ harness linking the same static libs, run standalone under
`valgrind` memcheck on the exact bytes ytool fed it) were all ruled out
one at a time.

Root cause: `PrecompMedia.pas`'s `MediaScan1` builds a stack-local
`_StrInfo1` field-by-field for WAV/FLAC, JPEG-family, and MP3 streams, but
never assigned `.Resource` — unlike `PrecompLZMA`/`PrecompSearch`, which
give that field real meaning. FPC doesn't zero-initialize local stack
records, so it held leftover stack garbage that gets copied into
`TStreamHeader.Resource` and written into the `.pmp` verbatim. `valgrind`
directly confirmed a "`write(buf)` points to uninitialised byte(s)" on
this exact field. Decode never reads it back, which is exactly why
round-trip correctness always held while the file's own bytes varied.

Fixed with `SI.Resource := 0` in all three blocks. Verified: zpaq-std's
exact repro (a `.tar` with 6 gz + jpg streams, all 7 relevant codecs
enabled, `-t1`) now gives the same SHA256 across 5 repeated runs
(previously 5/5 different); isolated down to a single `-mbrunsli` stream,
same result. Round-trip verified, full regression 378/378.

That first fix (commit `c052153`) turned out to be **incomplete**: zpaq-std
re-ran their exact repro against it and still got 5 different SHA256s.
The same root cause recurred in every other codec module that builds a
fresh stack-local `_StrInfo1` without setting `.Resource`:
`PrecompPackPNG` (PNG family), `PrecompLZO` (`lzo1x`), `PrecompLZ4` (both
`lz4` and `lz4f`), `PrecompZSTD`, `PrecompOodle` (dead code in any open
build, fixed anyway for consistency), and `PrecompZLib` (both its own
`PNG_CODEC` branch and the general zlib/deflate branch — meaning the
earlier "`-mzlib` alone is stable" observation was apparently just a
lucky, coincidental stack layout, not genuine immunity). Fixed identically
everywhere (commit `db4410b`). Verified: zpaq-std's repro now gives
identical SHA256 across 5 repeated runs **and** across `-t1`/`-t4`/`-t8`
on the same input. Round-trip verified, full regression 378/378.
