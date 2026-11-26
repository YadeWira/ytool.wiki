# Testing and Regression Suite

`tests/regression.sh` is the safety net for the whole project: it verifies bit-exact
reversibility (`decode(precomp(x)) == x`) across a corpus and every codec/flag
combination that matters, and exits non-zero the instant any round-trip fails.

**A round-trip alone cannot tell a working codec from a dead one.** A codec that fails to
reproduce a stream stores it literally, and a literal store round-trips perfectly. With
all six plugin libraries deleted, this suite used to report `399 OK, 0 FAIL`. So it also
checks *engagement* — see [below](#engagement-assertions).

## Synthetic corpus: `gen_corpus.py`

Deterministic (fixed seed, xorshift64 PRNG — same corpus every run) generator
producing 15 files always and up to 9 more when an optional tool is present, each
targeting a specific code path:

| File | Targets |
|---|---|
| `01_empty.bin` | Zero-byte edge case |
| `02_one_byte.bin` | Single-byte edge case |
| `03_tiny_text.bin` | Trivially small input |
| `10_random_2m.bin` | 2MB incompressible data — pure reversibility, no streams detected |
| `11_text_8m.bin` | 8MB highly-repetitive text — high-ratio compression, no embedded streams |
| `20_zlib_streams.bin` | Real zlib streams at multiple levels, interleaved with noise |
| `21_zlib_many.bin` | 200 small zlib streams — stresses the scanner/counter |
| `22_raw_deflate.bin` | Raw deflate (no zlib header) interleaved with noise |
| `23_dup_streams.bin` | 30 distinct zlib streams × 3 identical copies each — exercises `-dd` deduplication |
| `24_zlib_mixed.bin` | Eight zlib streams at mixed levels, window sizes and strategies — some reproduce and some do not, which tells `-X` (final failures only) apart from "any failed attempt" |
| `30_over_chunk_20m.bin` | ~20MB of zlib streams, deliberately crosses the 16MB chunk boundary |
| `60_wav_pcm.bin` | Synthetic RIFF/WAV PCM — exercises the FLAC/WavPack lossless audio codecs |
| `61_png_min.bin` | PNG container, pixel data is pure noise — exercises the classic `-mpng` (deflate re-encode, doesn't care about pixel structure) |
| `62_png_photo.bin` | PNG container with a real gradient (spatial correlation) — written for packPNG (WebP-lossless), removed in 0.9.9a; still covered by `-mpng` |
| `63_lzma_alone.bin` | Raw LZMA1 in the unknown-size / end-marker form `xz --format=lzma` actually writes |
| `64_jpeg2000.bin` *(optional)* | A lossless JP2 file and a lossy raw J2K codestream between noise — exercises `-mpja`'s JPEG 2000 detection (the JP2 box walk and the J2K tile-part walk); needs Pillow built with OpenJPEG |
| `70_lz4f.bin` *(optional)* | Real LZ4 frame, no checksum — needs the python `lz4` module |
| `71_jpeg_min.bin` *(optional)* | Real baseline JPEG — needs Pillow |
| `72_mp3_min.bin` *(optional)* | Real CBR MP3 with LAME tag — needs the `lame` CLI. Kept in the corpus, but with no codec expectation since packMP3 was removed in 0.9.9a (ytool has no MP3 codec until PMPA is stable) |
| `73_lz4f_crc.bin` *(optional)* | LZ4 frame **with** a content checksum, 4 MB blocks — what the `lz4` CLI writes |
| `74_lz4f_64k.bin` *(optional)* | Checksummed frame with **64 KB** blocks at level 9 — the case the destination bound was 4 bytes short for |
| `75_lz4f_fast.bin` *(optional)* | Frame at the CLI's default **fast** level — unreachable while the level search started at 2 |
| `76_zstd_levels.bin` *(optional)* | Four zstd frames (levels 1/3/9/19) **with** checksum — what the `zstd` CLI writes; needs the python `zstandard` module |
| `77_zstd_nocheck.bin` *(optional)* | A zstd frame with neither checksum nor content-size field |

The optional files degrade gracefully: if the generating tool isn't present, the file
simply isn't written and its methods run over one fewer corpus file (still reversible,
just without real coverage for that codec on that machine).

### The material matters as much as the assertion

Two lessons are built into these generators, both learned by shipping a broken codec:

- **Generate data the way real tools do.** Library bindings choose conservative defaults
  and CLIs choose useful ones, and the two diverge systematically. The python `lz4.frame`
  and `zstandard` modules write frames *without* a content checksum; the `lz4` and `zstd`
  CLIs write them *with* one. The first zstd corpus built on the module's defaults
  exercised exactly the case that already worked, and reported `4/4` against a codec that
  was `0/4` on every CLI-written file. The generators pass CLI-equivalent settings.
- **Use a payload that discriminates between strategies.** A repeated literal collapses
  to the same bytes under every compression level — 100 KB of one phrase came out as 45
  identical bytes at zstd levels 1, 3, 9 and 19 — so a file built from it passes whether
  the level search works or not. The lz4 and zstd files use a small vocabulary in random
  order instead, and each was checked against a build with the relevant fix reverted.

## Real-format seed corpus: `testdata/`

A separate, gitignored directory of real sample files by format:
`gz/ jpeg/ mp3/ pdf/ png/ tiff/ wav/ wav_wp/ zip/` — not generated by `gen_corpus.py`,
used for ad-hoc/manual verification against real-world files rather than the automated
regression run.

## `regression.sh`

**`METHODS`** — 19 method strings tested against **every** corpus file:

```
""  "-mzlib"  "-mzlib+zstd"  "-mzlib -dd"  "-mzlib -dd1"
"-mzlib -r zstd"  "-mzlib -r xor"  "-mzlib -r aes"  "-mzlib -r rc4"
"-mlzo1x"  "-mwavpack"  "-mflac"
"-mpng"  "-mpreflate"
"-mlz4f"  "-mzstd"  "-mpja"  "-mbrunsli"  "-mlzma"
```

`-mzstd` was absent until recently — the codec existed and the suite never named it, so
nothing noticed it stop working. `-mreflate` was taken out of the list first (it needed
closed DLLs that are not built here, so it reported `0 / 0` everywhere and added cases that
exercised nothing), and the codec itself was removed in 0.9.9a (see
[Codec Reference](Codec-Reference)). `-mpja` replaced `-mpackjpg` in 0.9.9a, when PJA
replaced packJPG; `-mpackpng` and `-mpackmp3` left the list in the same release, with
their codecs.

(`-dd` exercises in-memory dedup; `-dd1` exercises an external `srep64`
(not included) — falls back silently to in-memory dedup if the binary isn't present,
still reversible either way; `-r zstd`/`-r xor`/`-r aes`/`-r rc4` exercise the
reassign mechanism — the only way to exercise `PrecompCrypto.pas` at all, since its
own `Scan1` is a no-op.)

**Baseline combination count**: the 15 always-generated corpus files × 19 methods =
**285 round-trips**; each optional file that gets generated adds 19 more (all 9: 456).

If `gcc` + `liblzo2` are available, the script additionally compiles `tests/lzo_gen.c`
on the fly to synthesize one more corpus file, `50_lzo1x.bin` — a real, detectable
`lzo1x` stream (the codec had no dedicated test coverage before this was added) — for
**+19 more**. Under `FULL=1`, one more file — a 300MB slice of
`test-files2.tar` (a large, gitignored real-world sample tarball, not committed) — adds
**+19 more**.

## Engagement assertions

**`CODEC_EXPECT`** lists, per corpus file and method, the minimum number of streams that
must actually be *processed*. Below it the suite reports `*** CODEC MUERTO (0 streams
procesados) ***` and fails. They are minimums, not equalities: a codec bump can
legitimately change how many streams are detected, and an exact threshold would break on
an improvement instead of a regression. **`STAGE_EXPECT`** does the same for pipeline
stages (`-mzlib -dd1` must show three `>>` stages, not collapse to one). The JPEG entries
are `71_jpeg_min.bin|-mpja|1`, `71_jpeg_min.bin|-mbrunsli|1` and, for JPEG 2000,
`64_jpeg2000.bin|-mpja|2`. The `62_png_photo.bin|-mpackpng|1` and
`72_mp3_min.bin|-mpackmp3|1` entries went with their codecs in 0.9.9a.

`ALLOW_MISSING_CODECS=1` disables the codec assertion and prints a warning saying so. CI
sets it, because CI does not build the plugin libraries; the release script does not,
and runs the suite in strict mode as a gate.

Two limits, stated rather than assumed covered:

- **Dead, not degraded.** The assertions catch a codec that processes nothing. A codec
  that gets much worse but still processes something passes; that would need a threshold
  against a recorded reference.
- **Not on Windows.** Stream counts are read from `ytool`'s status output, which on
  Windows goes straight to the console and survives neither PowerShell nor `cmd.exe`
  redirection. Windows engagement is checked by comparing `.ytp` sizes instead.

The earlier note on this page — that `-mlz4f` detected frames but never reproduced them,
"a known, documented limitation, not a bug" — was wrong about the second half. It was
two bugs (a destination bound missing the checksum, and a level search that skipped the
level the CLI uses), both since fixed. A limitation that only ever produces a literal store
deserves suspicion, because that is exactly what a broken codec looks like.

## Environment toggles

- **`NO_BUILD=1`** — skip the native-object build and the `fpc` compile step entirely;
  test whatever `./ytool` binary already exists. Exits with code 3 if it's missing or
  not executable.
- **`FULL=1`** — additionally include the 300MB real-world slice described above.
- **Default** (neither set) — rebuilds native objects + the FPC binary, then runs only
  the synthetic corpus (285 combinations plus 19 per optional file and for
  `50_lzo1x.bin`, depending on which tools the machine has).

## Running it

```bash
tests/regression.sh              # full rebuild + synthetic corpus
NO_BUILD=1 tests/regression.sh    # test the existing binary
FULL=1 tests/regression.sh        # + the 300MB real-world slice, if present
```

A failure prints which file/method combination didn't round-trip and exits non-zero —
any change that breaks `decode(precomp(x)) == x` fails the suite immediately.

## Build/source caches

`contrib/.csrc/` (third-party sources cloned by the `build-*.sh` scripts) and
`.fpcout/` (FPC's compiled-unit output directory) are both gitignored — regenerated
on demand, never committed.
