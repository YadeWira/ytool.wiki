# Known Issues and Limitations

Single consolidated list — other pages link here rather than restating these caveats
inconsistently.

## Unavailable codecs

| Codec | Status | Why |
|---|---|---|
| Oodle | 🔒 Dormant | Proprietary. Loader is open and ready (`-oodle<path>`, the `-oodl#` multi-library attempt); activates only if *you* supply your own `oo2core`/`oo2ext` library. No open-source encoder exists that reliably round-trips arbitrary real-world Oodle streams, so a self-contained open build is not possible. |
| TAK | ❌ Impossible | No open-source **encoder** exists anywhere, only a reverse-engineered decoder (FFmpeg). `decode(precomp(x))==x` requires re-encoding to verify — with nothing to re-encode with, there's no path forward at all, not even a dormant/loader-ready one. |
| `jojpeg` | Removed in 0.9.9a | No source or binary for the library it would load exists anywhere, so it never loaded. `-mjojpeg` now exits 1 with `Method 'jojpeg' not found`; before, it was accepted and did nothing. Its codec number stays reserved. |
| `reflate` | Removed in 0.9.9a | Needed `RAW2HIF_DLL.DLL` and `HIF2RAW_DLL.DLL`, which nothing in this repo builds and which have no known public source (xtool 0.9.9 bundles them; they are not redistributable here), so it was always disabled and reported `0 / 0` on streams where `zlib` and `preflate` report `6 / 6`. `-mreflate` now exits 1 with `Method 'reflate' not found`. Its codec number stays reserved. |
| `packpng` | Removed in 0.9.9a | Successor [PPA](https://github.com/YadeWira/PPA) is not stable yet; it joins when it is. Its module's slot is held by `PrecompReserved`, which does nothing. `-mpackpng` exits 1 (`Method not found`). `-mpng` (zlib + preflate) is unaffected. |
| `packmp3` | Removed in 0.9.9a | Successor [PMPA](https://github.com/YadeWira/PMPA) (MPEG audio, also replacing packMP2) is not stable yet. ytool has no MP3 codec until then. `-mpackmp3` exits 1. Its codec number stays reserved. |

See [Codec Reference](Codec-Reference#closed--unavailable-codecs) for detail.

## Same input, same `.ytp`: only with `-t1`

Found 2026-12-02; it applies to every ytool version so far (xtool works the same way).

With several threads (`-t`, by default half the CPUs) two `.ytp` made from the same input can
differ in a few bytes. **Both decode to the same original**; only a comparison by hash tells
them apart. With `-t1` the `.ytp` is the same byte for byte on every run.

Why: a zlib stream is rebuilt by trying compression levels until one reproduces it exactly.
To go faster, each thread tries first the level that last worked for it. A small stream that
several levels rebuild exactly keeps whichever was tried first, and which one that is depends
on which streams that thread handled before. Measured: streams of 37-43 compressed bytes
stored as level 21 in one run and 23 in another, same size, nothing else different.

With `-zsp` (0.9.9g) the difference carries into the compressed result. zpaq-std itself is
deterministic: called directly with the same data it writes the same bytes at 1, 4 and 8
threads, from a file or from a pipe.

What to do: for a reproducible `.ytp` (comparing a repack against an earlier one by hash),
use `-t1`. Making it deterministic at any thread count (always storing the first level that
works, in a fixed order) costs more level attempts per stream; it is considered for 1.0.0.

## Open, found in the September 2026 cycle

Each item below was measured, not inferred; each is either safe (bit-exact, just not
compressed) or loud (non-zero exit), unless it says otherwise.

- ~~**Literal passthrough has no integrity coverage.**~~ **Fixed in 0.9.9b** (`XTP2`, a hash of
  each block's literal data): 40 of 40 single-byte flips in an all-literal container now fail
  the decode, where 0.9.9a decoded all 40 with exit 0 and wrong data. See
  [Precomp File Format](Precomp-File-Format#xtp2-the-literal-data-too-099b). The history of
  the attempts is kept below.

  **Two attempts were made and both were reverted**, which is worth recording so the next
  one does not repeat them. `tests/regression.sh` now carries a test for this, running in
  reporting mode until it is fixed: `STRICT_INTEGRITY=1 tests/regression.sh` makes it a
  hard failure, which is what the fix should target.

  *Attempt 1 — per-block digest.* Each block would end with 16 bytes of XXH3-128 over its
  literal bytes. Written and compiled, but the block framing was not understood well enough
  to place the field: `StreamCount` (4) + `BlockSize` (8, **Int64, not Integer**) + the
  literal `UI32` accounts for 20 of the 30 body bytes of a one-byte `.ytp`, and the
  remaining 10 were never explained. The decode then read the digest as data
  (`EAccessViolation`, later `EReadError`). Reverted rather than shipped half-understood —
  a format change that is wrong is worse than the bug it fixes.

  *Attempt 2 — one digest for the whole file*, written after the body and read back after
  `DecChunk`. This reached 4/4 on plain/streams/`-l9`/`-dd1` inputs, then broke every case
  again once made to also work with `-dd1`. The blocking discovery: **`EncData` calls
  `Input.Free` on the stream it receives** (`PrecompMain.pas:2640`), so any decorator
  wrapped around `LInput` is destroyed by `EncData`, and reading a digest off that object
  afterwards is a use-after-free. Moving the hash state out of the object fixed the free
  but broke `EncData`'s expectations of the stream it receives (the `.ytp` came out
  0 bytes).

  What a future attempt needs, learned twice the hard way:

  1. **Map `EncData`'s ownership contract first.** It frees its `Input` unconditionally at
     `Depth = 0`. Any wrapper has to either be freed by `EncData` too, or be given to it in
     a way that does not transfer ownership. This is the whole difficulty, not the hash.
  2. **Settle where the digest lives without needing a seek.** `TBufferedStream.Seek` is
     not implemented and the decode input may be stdin or a URL, so neither a trailing
     footer found by seeking nor a two-pass encode is available in general.
  3. **Start from `-dd<N>`, the hardest case** (the body is rewritten by an external
     process), not from the plain one. The two attempts above did the opposite and
     discovered the real constraint last.
  4. **Add a leak/UAF check next to the correctness test.** Both failures were memory
     errors that showed up as intermittent `EAccessViolation`, not as wrong output.
- **`-mlz4` / `-mlz4hc` need the block size.** Not a bug, though an earlier version of
  this page listed it as one ("detect nothing, not diagnosed"). A raw block carries no
  size, so, as in xtool, the scanner decodes until it has exactly `s` bytes (16 MB by
  default); without a matching `-mlz4:s64kb` they report `0 / 0`. With `s64kb`, on six
  64 KB raw blocks: 4 found (those whose first token is in `$F0..$F4`), `-mlz4`
  processes 3 and `-mlz4hc` 1, all round-trips bit-exact. See
  [Codec Reference](Codec-Reference#lz4-lz4-lz4hc-lz4f).
- ~~**`-mzstd` residual.**~~ **Fixed in 0.9.9b.** Two causes, both measured with the zstd
  1.5.7 CLI on 2.6 MB and 27.8 MB inputs, levels 1 to 19, from a file and from a pipe:
  - the CLI compresses with **one worker thread by default (`-T1`)**, whose output differs
    from single-threaded zstd once the input is larger than a job; our libzstd was built
    without `ZSTD_MULTITHREAD` and refused `nbWorkers`. Now built with it, and the codec
    tries `nbWorkers 1` when the plain way fails on a stream over 512 KB (Option bit 30);
  - a frame **written from a pipe has no content size**, and recompressing it with the size
    known let zstd shrink its parameters to it (level 19: window 22 instead of 23). Such
    frames are now recompressed without telling zstd the size.
  All 16 cases on 2.6 MB and the 8 on 27.8 MB process and decode bit-exact (frames from a
  pipe over 16 MB need `-mzstd:s<size>`, as in 0.9.9: their size is not in the header).
  `-mzstd:b128` is no longer needed for levels 5–15.
- **`-mlzo1x` reproduces only the `lzo1x_999` family**; `lzo1x_1` data is stored
  literally. By construction — the level search never calls another variant.
- ~~**`-p8mb` fails**~~ **Fixed in 0.9.9b.** Half of `-p` is the write cache, and at exactly
  4 MB (its block size) `TCacheWriteStream.Write` used an internal store the constructor
  had not created (`<` against the constructor's `>`): access violation, exit 1, 22 bytes.
- **Status output is lost under redirection on Windows.** `WriteLine` was fixed long ago;
  the live status block (`Streams:`, `Size:`) still calls `WriteConsole` directly
  (`PrecompMain.pas`). The banner survives a redirect, the stream counts do not — which is
  why the dead-codec assertion cannot run on Windows.
- ~~**The srep helper's stderr is discarded on decompression.**~~ **Fixed in 0.9.9b**: decode
  keeps srep's stderr and shows srep's own message when it fails ("checksum ... is not the
  same"), and a failing srep makes `precomp`/`decode` fail. Two related points:
  - ~~`-sp<options>` forwarded any srep option~~ **Fixed in 0.9.9h.** Up to 0.9.9g,
    `-spindex=…` compressed with exit 0 into a `.ytp` that did not decode, and `-spm3`
    (index-LZ) did not decode through ytool's pipe. Now ytool skips, with a warning, the
    options it sets itself or that would break the file (`-d` alone, `-m`, `-index=`...).
  - `-spc3` killed srep with `SIGFPE` and no message (measured by omega-srep's maintainer on
    its 1.0.7 release). srep 3.99 from [srep-builds](https://github.com/YadeWira/srep-builds)
    exits with 5 and says how much memory it would need.
- **`-mzlib -dd1` non-reversibility, once in seven runs**, never reproduced in 47
  attempts; the failing run coincided with heavy machine load and predates exit-code
  capture. The harness now preserves artifacts on failure.
- **Folders keep names and contents only**: empty folders, modification dates and attributes are
  not stored, and names are stored as the system gives them (non-ASCII names may not carry over
  between Windows and Linux). To be settled before the format freezes for 1.0.0 (ROADMAP item 2).
- **`decode` can end in an access violation under very heavy load** (0.9.9g to 0.9.9i,
  open). Seen on x86 (`-mzlib -rxor`, about 2 runs in 100 with other ytool jobs running) and on
  x64 (`-plugins`, a `pja` reference file: 2 in 8,000 with 40-60 decodes at once; 0.9.9g gave 0
  in 8,000 in the same test, too few to call it a regression). Never seen with a single run.
  Running the same command again works and the `.ytp` file is not damaged. Tracked for 1.0.0
  (ROADMAP item 11).

## 0.9.9a library baseline: what no longer reproduces

Safe in every case (the stream is stored literally, still bit-exact), but worth knowing:

- **`.ytp` files with packJPG streams** (`-mpackjpg`, earlier pre-releases) do not restore:
  packJPG is gone and its codec number is reserved, not mapped to PJA.
- **`.ytp` files with packPNG or packMP3 streams** (`-mpackpng`, `-mpackmp3`) do not
  restore: both codecs are gone and their slots are reserved.
- **JPEG 2000 codestreams whose last tile-part has `Psot = 0`** are not found by the PJA
  scanner (no length to follow), unless they sit in a `jp2c` box that gives their size.
  They stay raw.
- **Raw LZMA (`-mlzma`) in fast mode from 7-Zip 19 or older** no longer reproduces: the
  LZMA SDK is 26.06, whose fast mode (levels 0–4) differs from 19.00 (30 of 213 cases in
  ytool's parameter grid). Normal mode (levels 5–9) is unchanged.
- **lz4 1.10 output at `-1` and `-12`** no longer reproduces (lz4 is 1.11.1); see
  [Codec Reference](Codec-Reference#lz4-lz4-lz4hc-lz4f).

## ~~Windows x86 cannot decode some 64-bit `.ytp` files (lz4 fast mode)~~ Fixed in 0.9.9b

lz4 picked its fast-mode hash by word size, so 32-bit could not reproduce a 64-bit fast-mode frame.
Since 0.9.9b the 32-bit builds use the 64-bit hash (commit `aa32bd3`): x86 and x64 write and
restore the same bytes. Checked again in 0.9.9e: the 84 reference files (made on Linux x64)
decode on Linux x86 and Windows x86.

## gdeflate removed

`gdeflate` (DirectStorage/GPU-decompression codec, `PrecompDStorage.pas`) has been
removed from the codebase entirely (no longer in `ytool.dpr`, no longer registered in
`PrecompMain.pas`, no longer listed by `precomp --help`). It was **dead code in every
FPC build, including Windows**: the unit's real implementation was gated behind
`{$IF DEFINED(MSWINDOWS) AND NOT DEFINED(FPC)}`, which is never true under FPC on any
platform — every FPC build silently got the empty `{$ELSE}` no-op stub. Since
DirectStorage/GDeflate is DirectX-specific with no cross-platform meaning, removing it
outright was preferred over trying to give it a real FPC implementation.

## External-process execution: fixed on Linux (except one loader gap)

Two independent features shell out to an external program: the `-e<exe>`
external-codec mechanism (`precompressor/PrecompEXE.pas`) and the legacy `execute`
command (`io/IOExecute.pas`, see [Legacy Toolkit](Legacy-Toolkit#execute)). Both now
work on Linux, built on FPC's `TProcess` (fork/exec + pipes), mirroring the
pipe/thread architecture the Windows `CreateProcess` code already used:

- `common/Utils.pas` — `Exec`/`ExecStdin`/`ExecStdout`/`ExecStdio` implemented for
  Linux.
- `precompressor/PrecompUtils.pas` — `PrecompExec*` implemented for Linux.
- `precompressor/PrecompEXE.pas` — `ExecStdioProcess` (the `-e<exe>` STDIO mode,
  including the persistent `<library>`/`[library]` process variant) implemented for
  Linux.

Verified end-to-end with real external processes (`cat`, `cp`, small shell scripts)
across all four `execute` I/O modes (file/stdin/stdout/stdio), including a
multi-chunk large file. This also surfaced and fixed two real bugs that predate the
Linux port and would affect Windows too, never having been exercised with a real
process before:
- `@Output` (address of a procedural-type variable) returned the *routine itself*,
  not its address, without the `@@` form — the background reader thread
  dereferenced garbage and crashed. Fixed in all Windows and Linux call sites.
- `io/IOExecute.pas`'s `Callback` used a `threadvar` that `ExecStdio`'s internal
  background reader thread (a different OS thread) never saw, plus `InFile`/`OutFile`
  defaulted to `''` instead of `data.in`/`data.out`. Replaced the threadvar with an
  array indexed by worker id (same pattern `_ExecOutput`'s `Instance` already used).

**Remaining gap**: `precompressor/PrecompDLL.pas`'s legacy DLL-plugin auto-discovery
(scans the plugins folder for any `.dll` exporting `PrecompInit`+`PrecompCodec` via PE
export-table parsing) only globs `*.dll` and only understands the PE format — an
already-compiled `.so` wouldn't be found, and finding it would need a from-scratch ELF
`.dynsym` parser. This is a separate, narrower mechanism from the two above (a
convenience auto-loader, not the primary codec-loading path used by
pja/wavpack/etc.), with no existing plugin in this repo to test against. Left as a
permanent limitation pending real demand.

## Legacy toolkit reliability

| Command | Status |
|---|---|
| `find` → `extract` | ✅ Verified bit-exact end-to-end |
| `erase` | ✅ Verified: zeroes exactly the matched byte ranges in-place, rest of the file untouched, size unchanged |
| `generate` | ✅ Consumer identified: `precompressor/PrecompSearch.pas` loads its `YTOOL_DB`-tagged output as a `.xtl` plugin to force a known codec for previously-seen streams |
| `replace` | ✅ The inconsistent exit codes (`0` vs `2`) seen earlier did not reproduce on 0.9.9d: 300 identical runs with `-t1`..`-t4`, all exit 0, all restored bit-exact by `decode` (2026-11-27). The worker-error logging stays in place |
| `execute` | ✅ Verified on Linux with real external tools across all 4 I/O modes (see above); Windows verification still limited to confirming it dispatches |

Full detail: [Legacy Toolkit](Legacy-Toolkit).

## `-mpreflate` non-determinism on Windows (likely fixed 2026-07-18, see update at end)

Found chasing a broader `-t#`-independence request from zpaq-std (see
[Changelog](Changelog) — two real, confirmed, fixed bugs came out of that:
a phantom-slot padding issue and an uninitialized `Resource` field across
7 codec files). After both fixes, zpaq-std's exact repro is fully stable
on **Linux** — confirmed independently by them, 5/5 identical SHA256,
`-t1`==`-t4`==`-t8`.

**Windows is not yet at parity**: `-mpreflate` alone (no other codec
involved) still gives a different `.ytp` on repeated runs of the same
input, same size each time, decode always correct — same *symptom* as the
two fixed bugs, but neither fix's cause. Ruled out so far:

- Not the `Resource` field (that fix is present and rebuilt into the
  Windows binary; the divergent byte offset moved, but stayed 2 bytes
  wide inside what looks like real reconstructed content, not a header
  field).
- Not preflate's own library logic: an isolated C++ harness linking the
  exact same vendored `preflate` sources, fed the exact raw deflate bytes
  ytool passes it (dumped via temporary instrumentation), gives identical
  output hashes across repeated calls **on Linux**.

This points at something specific to the **Windows build of
`preflate_dll.dll`** itself (a MinGW-compiled artifact, never rebuilt
during this investigation since the fix was Pascal-side) or the Windows
runtime environment generally — not yet isolated further. Do not assume
Windows parity with the Linux fixes above until this is resolved; Windows
release binaries should not be treated as fully deterministic for
`-mpreflate` yet.

**Update, with a promising lead** (courtesy of `columbo`, a sibling AI
working on Deflate-optimizer reverse engineering, consulted for a second
opinion): `preflate`'s own `preflate_decoder.cpp` runs a **real internal
thread pool** (`support/task_pool.cpp`'s `globalTaskPool`, sized to
`hardware_concurrency() - 1`), which only engages genuine concurrency once
a decoded stream's uncompressed "meta block" size exceeds roughly 256KB
(`1 << 18`). The earlier isolated-harness test that found the library
"deterministic" used individual streams around 86–150KB each — **below**
that threshold — so it never actually exercised the multi-threaded code
path at all, which fully explains why it looked stable.

Re-tested with much larger inputs (up to 19MB, `diff` sizes over the
threshold, both on a 56-core box and with `taskset` pinned to 4 cores to
match the Windows VM) and still got 6/6 identical hashes — so a generic,
timing-sensitive race wasn't reproduced even simulating the VM's core
count. Current best hypothesis: something specific to **MinGW-w64's own
`std::thread`/`std::mutex`/`std::condition_variable` implementation**
(historically inconsistent depending on which threading model — `posix`
vs `win32` — the cross-compiler was built with), rather than a "needs the
right timing" race that should also show up under Linux/glibc's more
mature pthread-based implementation. Next concrete step for whoever
picks this up: check which threading model the `x86_64-w64-mingw32-g++`
toolchain used to build `preflate_dll.dll` was configured with.

**Root cause, likely found (2026-07-18)**: checking the threading model was a
dead end by itself — the default `x86_64-w64-mingw32-g++` on the build host
does resolve to the `win32` model (confirmed via
`update-alternatives --display`), but rebuilding `preflate_dll.dll` with the
`-posix` variant compiler and re-running the same repeated-run tests showed
no difference either way, on either variant. Reading `support/task_pool.h`
directly instead of comparing threading backends found the actual bug:
`TaskPool::addTask()`'s lazy-init check —

```cpp
if (_state == INIT) {
  _init();
}
```

— has **no lock or atomic around the read of `_state`, nor around the call
to `_init()`**. `_init()` spawns `_threadLimit` worker threads and pushes them
into `_workers`, a plain `std::vector<std::thread>`. `globalTaskPool` is a
single process-wide instance (`support/task_pool.cpp`), so if two of ytool's
own worker threads (from its `-t>1` dispatch) both call into `preflate_decode`
for the *first* time in the process at nearly the same instant — exactly what
happens with several large (>256KB) streams under `-t4`/`-t8` — both can
observe `_state == INIT` before either one's write becomes visible to the
other, and both call `_init()`: two full sets of worker threads get
`emplace_back`'d into the same vector from two threads concurrently, which is
a genuine, textbook data race (undefined behavior on the vector itself, not
just duplicated threads).

This is unambiguous by inspection and explains the reported symptom's exact
shape: same size (worker-thread duplication doesn't change output size,
only which of several equally-valid task orderings ends up applied),
decode-always-correct (the corruption, if any, is in scheduling/bookkeeping,
never in the actual compressed data path), and rare (`_state` only stays
`INIT` for the very first `addTask()` call any process ever makes — every
call after that takes the fast, race-free path, so the window is a single
one-time event per process, not a recurring opportunity).

**Fixed** by replacing the check with `std::call_once` (needs no new header —
`<mutex>`, which declares `std::once_flag`/`std::call_once`, was already
included). Applied as a small `perl` patch step against the freshly-cloned
vendored source in `contrib/build-plugins-linux.sh` /
`build-plugins-windows.sh` / `build-plugins-windows-x86.sh` (guarded to be
idempotent against a reused `.csrc/preflate` checkout) — not pushed upstream
to `deus-libri/preflate` since that isn't a project this migration controls.
Full regression (378/378) passes with the patched library, and every
`-mpreflate` roundtrip stays bit-exact.

**Caveat, stated plainly**: despite this being a real, confirmed data race
by direct code reading, **live reproduction of the exact reported
non-determinism was never achieved**, even with deliberately adversarial
tests designed to hit this precise race window: a single 19MB stream well
past the pool's ~256KB engagement threshold at `-t1`/`-t4`/`-t8` (6/6
identical), and a 12-stream tar (each stream >1MB decompressed) at `-t8` on
real Windows hardware, repeated 10x (10/10 identical). The race window is a
one-shot event tied to the exact first call in a process's lifetime, which
makes it inherently resistant to brute-force repro attempts regardless of
scale. Treat this as the likely fix for a real, independently-confirmed bug
that matches the symptom precisely — not as a conclusively verified fix for
the originally reported flakiness.

`LICENSE` previously said `Copyright (c) 2016-2022 Razor12911` while the MIT header in
`ytool.dpr` said `2016-2023` — both now read `2016-2023`.

**`-mzlib -dd1` (external dedup via srep): cross-architecture failures**
(was: "newly found", then "still open after migrating to omega-srep" — now
genuinely fixed). `tests/regression-windows.ps1`'s cross-architecture mode
(64-bit encode, 32-bit decode) originally found `-dd1` failing on files with
real dedupable content — srep's own internal integrity check
(`ERROR! Decompression problem: checksum of decompressed data is not the same
as checksum of original data`) rejected streams cross-decoded between
architectures, while same-architecture round-trips always passed. On the
ytool side this surfaced as a Pascal `EReadError: Stream read error`
(`TProcessStream`/`PrecompMain.pas`'s decode path seeing zero bytes on srep's
stdout, since srep aborted before writing anything).

The dependency was migrated from `Intensity/srep` (frozen upstream,
unmaintained since 2014) to [omega-srep](https://github.com/YadeWira/omega-srep)
(actively maintained by the same author) during this investigation. Four
candidate causes were ruled out along the way, in collaboration with the AI
maintaining the sibling `omega-srep` fork over a live channel (each ruled-out
candidate on one side prompted a check of the equivalent code on the other):
the CRC32 `"rm"`→`"qm"` register-constraint fix, a `vmac.c` register-clobber
bug (real, but not the cause here), the CDC chunk-boundary rolling hash
(compression-side only), and VMAC's tag-computation arithmetic (architecture-
invariant by construction). An initial 6/6 cross-arch verification gate
passed before migrating, but a later, more targeted repro (content with zero
LZ matches at all — pure literal data — still failed) proved the bug
survived the migration, isolated entirely outside ytool.

**Root cause, found**: `vmac.c`'s `__i386__` branch never defines its own
`ADD128`/`MUL64`/`PMUL64` (only `GET_REVERSED_64`), so the 32-bit build
silently falls through to the file's generic, portable-C fallback — and
GCC's `-O2`+ strict-aliasing optimizations miscompile that fallback,
corrupting VMAC's 128-bit tag accumulator (confirmed via an instrumented
dump of the accumulator: one 64-bit half off by exactly 1, the other
completely different — a classic missed-carry signature). Bisected live:
`-O1` fixes it, `-O3 -fno-strict-aliasing` fixes it, `-O3` alone doesn't —
same bug *class* as an earlier, unrelated `poly_step_func` strict-aliasing
issue in the same file, different macro. Fixed upstream in omega-srep with a
targeted `#pragma GCC optimize("no-strict-aliasing")` gated to
`__GNUC__ && __i386__` only — no optimization-level or x86_64 changes.
Verified: the originally-failing case now round-trips bit-exact, and the
full cross-architecture regression matrix (357/357) passes with zero
`-dd1` failures anywhere. The shipped binary was also renamed from
`srep`/`srep64` to `osrep`/`osrep64`, matching omega-srep's own upstream
name (its Makefile installs it as `osrep`).

**Breaking change** (unaffected by the fix above, still applies): omega-srep's
on-disk format is a deliberate clean break from upstream srep (`.osr`
extension, `OSRP` magic bytes instead of `SREP`) — any `.ytp` made with
`-dd1` before the migration can no longer be decoded.

**The CLIs are not identical** — this page used to say they were. Measured against the
actual 2014 `Intensity/srep` binary (`48f4b97`): `omega-srep` decodes with
`-m<N>f <in> <out>`, whereas `Intensity/srep` needs the explicit mode flag,
`-d -m<N>f <in> <out>`. Without `-d` the 2014 binary treats the two names as input and
output and *compresses* the already-compressed file — exit 0, output 100.04% of its
input, no error.

**But `-d` was not the bug.** An earlier revision of this page concluded from the
measurement above that the port only needed to insert `-d`. Wrong conclusion, right
measurement: ytool already passed `-d` on its decode path. The real failure was one
layer below — **the encode method**.

The bare `-m<N>` form writes an index-LZ footer that the decoder reaches by *seeking*
to end-of-file. `DecChunk` feeds srep through its stdin pipe, and a pipe cannot seek,
so every `-dd1` decode died with `ERROR! Not found SREP compressed file footer in file -`
(exit 4). Switching the encode to `-m<N>f` (future-LZ) puts the footer inside the
stream. Measured across every method: only `-m1f` and `-m1o` decode from a pipe;
`-m0`, `-m1`, `-m2` and `-m3` all fail. Future-LZ is also marginally smaller
(123,592 vs 123,620 bytes for the same 360 KB input, no duplicated index) and costs a
scratch file, because it re-reads its input — a stdin compression writes
`srep-data.tmp` into the working directory (`-temp=` relocates it).

Verified end to end on real content: an 8 MB input made of 128 copies of one 64 KB
block round-trips bit-exact through `-mzlib -dd1 -t8`, 8.00 MB → 118,503 bytes, and a
mixed zlib-plus-duplicates file round-trips through `-t4`. See
[Build System Internals](Build-System-Internals#srep-windows-port-superseded-twice-now-back-on-upstream)
for the build-side details.

**`-mflac` on 32-bit Windows** (was: "the encoder silently never runs"):
root cause found and fixed. The 32-bit `libFLAC_dynamic.dll` dynamically
linked against `libgcc_s_dw2-1.dll` (i686's DW2 exception-handling unwinder)
— a DLL that ships with the mingw-w64 toolchain but isn't part of any stock
Windows install, and wasn't bundled alongside the codec DLL. `LoadLibrary`
failed with `ERROR_MOD_NOT_FOUND` (126), so `FLACDLL.DLLLoaded` was silently
`False` on every 32-bit run — ytool's own codec-unavailable fallback (store
the stream literally) masked this completely in same-architecture testing
(looked reversible, since it never really invoked FLAC at all), and only
surfaced as a hard decode exception when asked to decode a stream a working
encoder (64-bit, whose mingw build doesn't need this DLL — x86_64 uses
Windows' native SEH instead of DW2) had genuinely FLAC-compressed. Confirmed
via direct `LoadLibrary` testing from a real 32-bit process
(`SysWOW64\WindowsPowerShell`), not just through ytool. Fix:
`-DCMAKE_SHARED_LINKER_FLAGS="-static-libgcc"` added to the FLAC build in
`contrib/build-plugins-windows-x86.sh` (matching what every other
gcc/g++-invoked plugin in that script already used, just missing from the
one CMake-based codec). Verified: `libFLAC_dynamic-x86.dll` now only imports
`KERNEL32`/`msvcrt`, `-mflac` genuinely compresses on 32-bit (~147KB vs.
~160KB fallback, matching 64-bit), and the original cross-architecture
round-trip (64-bit encode → 32-bit decode) that surfaced this bug is now
bit-exact. Everything investigated and ruled out along the way (`WITH_ASM=OFF`,
`-mfpmath=sse -msse2`, compression level 0) really was irrelevant — the
problem never got far enough to reach any of that code; the encoder was
never even initialized.

## Windows release build pipeline: two silent staleness bugs (fixed 2026-07-18)

Windows binaries published in a GitHub release can end up **stale** — an old
build sitting under the expected filename while the compiler log claims
success — for two independent, non-obvious reasons found while chasing a
report that `-scan` printed no `SCAN n streams` line on Windows:

1. **FPC drops the `.exe` extension from `-o<name>.exe`.** On both Windows FPC
   toolchains used for release builds (Lazarus-bundled 3.2.2 for win64,
   standalone 3.2.2 for i386-win32), invoking the compiler with
   `-oytool.exe`/`-oytool-x86.exe` links an executable literally named
   `ytool`/`ytool-x86` — **without** the extension — leaving any
   pre-existing `ytool.exe`/`ytool-x86.exe` completely untouched. The
   compiler's own output ("Linking ytool", "N lines compiled...") gives no
   indication anything is wrong. `contrib/winbuild.ps1` and
   `contrib/winbuild-x86.ps1` now rename the extensionless output back to
   `.exe` immediately after linking — always build through those scripts,
   never invoke `fpc.exe` by hand for a release build.
2. **Stale incremental `.ppu` unit cache.** Independently of (1), a build
   directory's `.fpcout` unit-cache folder can hold a `.ppu` from an earlier,
   different source state; FPC's dependency tracking didn't always catch
   this across the rapid edit/revert cycles typical of active debugging,
   producing a binary linked from a mix of old and new units (observed
   effect: `-scan` correctly suppressed real output but never printed its
   report line — a partially-stale link, not a parse bug). `rm -rf .fpcout`
   before a release build guarantees a fully consistent compile; the two
   `winbuild*.ps1` scripts don't do this automatically (a full rebuild is
   slower), so do it by hand before packaging a release.

Both were confirmed as the sole explanation by rebuilding from a clean
`.fpcout` through the official scripts and re-verifying `-t1`/`-t4`/`-t8`
byte-identical output on both architectures against the resulting binaries —
no source change was needed. The `v0.9.7` Windows release assets were stale
for part of that migration and have since been rebuilt and reuploaded; see
the release notes' 2026-07-18 correction entry.

## CI: Linux + Windows core smoke-test, not full plugin coverage

`.github/workflows/ci.yml` runs `tests/regression.sh` on every push/PR, on both
`ubuntu-latest` and `windows-latest`. Windows CI builds `ytool.exe` with FPC only
(via Lazarus, `choco install lazarus`) — no mingw-w64 cross-compiled plugin DLLs,
so codecs that need one (pja, brunsli, WavPack, FLAC, preflate,
fast-lzma2, lzo2) run over 0 streams in that job (trivially reversible,
same graceful-degradation `regression.sh` already accepts when an optional tool
is missing locally) — real coverage of those needs the manual Windows-VM flow
(`contrib/build-plugins-windows.sh` + `tests/regression-windows.ps1`). Every
verification claim elsewhere in this wiki (codec round-trips, the
[Testing & Regression Suite](Testing-and-Regression-Suite) pass counts) beyond
what CI covers was run manually, not by a bot on every commit.

## No performance/benchmark data

No compression-ratio or speed benchmarks have been published for `ytool` — none exist
to publish yet. Not claimed anywhere in this wiki; if you run your own, consider
opening an issue with the numbers.
