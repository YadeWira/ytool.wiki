# xtool 0.9.9: `-b` (brute), `-cfg<codec>` and zipcrypto

What 0.9.9's changelog calls "brute force parameter feature" and "precompression
configuration of zlib, lz4, zstd and oodle streams using -cfg[codec]", and 0.8.8's
"zipcrypto encryption support", worked out on 2026-11-25 from the 0.9.9_hotfix5 binary
(`objdump` of `xtool.exe`, PE32+) and checked by running it. Addresses are virtual
addresses in that binary.

## `-cfg<codec>`

Each codec unit's initialization walks `ParamStr(1..ParamCount)`; an argument that starts
with `-cfg<codec>` is cut after the prefix, `,` turned into `:`, and its fields read like a
codec's parameters (a key, then a number). So `-cfgzlib:st2` and `-cfgzlibst2` are the same.
The values go to globals that every encode attempt of that codec then uses.

| Option | Keys | What they set |
|---|---|---|
| `-cfgzlib` | `st`, `rl` | `st`: the deflate strategy, the last argument of `deflateInit2` (global `0x140363a00`; 0 default, 1 filtered, 2 Huffman only, 3 RLE). `rl`: reflate's level (`0x140363a04`). |
| `-cfgzstd` | `x`, `b`, `wl`, `hl`, `cl`, `sl`, `mm`, `tl`, `st`, `cs`, `ldm`, `lhl`, `lmm`, `lbs`, `lhr` | Each to `ZSTD_CCtx_setParameter`, only when ≥ 0: `wl` windowLog (101), `hl` hashLog (102), `cl` chainLog (103), `sl` searchLog (104), `mm` minMatch (105), `tl` targetLength (106), `st` strategy (107), `cs` targetCBlockSize (130), `ldm` enableLongDistanceMatching (160), `lhl` ldmHashLog (161), `lmm` ldmMinMatch (162), `lbs` ldmBucketSizeLog (163), `lhr` ldmHashRateLog (164). Globals `0x140364374` (x) to `0x1403643ac` (lhr), applied at `0x1402ae8eb`. An earlier reading of this page listed only the first seven. |
| `-cfglz4` | `x`, `b`, `ac`, `af`, `ds`, `le` | `x` (a size, `64kb`): the largest size a raw lz4 block may decode to when scanning (globals from `0x140363cb4`). `b` (a size): lz4/lz4hc compress in linked blocks of that size (`LZ4_compress_fast_continue`/`LZ4_compress_HC_continue`) instead of in one call. `ac` > 0: lz4 calls `LZ4_compress_fast` with it instead of `LZ4_compress_default`. `af`/`ds` ≥ 0: overwrite autoFlush and favorDecSpeed of lz4f's preferences before `LZ4F_compressFrame`. `le` ≥ 1: lz4hc calls the old `LZ4_compressHC2` instead of `LZ4_compress_HC`. |
| `-cfgoodle` | `st`, `cl`, `cr`, `ds`, `mm`, `b`, `x` | Oodle's compressor options; not measurable without the library. |

Measured, `-mzlib` on a file with eight zlib streams of mixed strategies (the corpus's
`24_zlib_mixed.bin`): default 5 / 8, `-cfgzlib:st1` 3 / 8, `st2` 1 / 8, `st3` 1 / 8. 0.9.9
uses only the strategy given; it does not try several.

**ytool**: `-cfgzlib:st<n>` since 2026-11-25, with the same results as 0.9.9 row by row. The
strategy is stored in each stream (zlib Option bits 13–14), so decode needs no option and
containers written before have 0 there, the default. `rl` has no use (reflate was removed).
`-cfgoodle` is not implemented.

**ytool**: `-cfgzstd:wl<n>:hl<n>:cl<n>:sl<n>:mm<n>` since 2026-11-26, and the other eight keys
(`tl st cs ldm lhl lmm lbs lhr`) since 0.9.9b. A configuration with only the first five is
packed into each stream's `Resource` as before; one with any other key is stored once as a
container resource, and `Resource` holds its index (bits 31 and 30 set), so 0.9.9a's containers
read as before and decode still needs no option. The values go to
`ZSTD_CCtx_setParameter` on every encode attempt, and are stored in each stream (its
`Resource` field), so decode needs no option. A frame written at level 9 with
`hashLog=18 chainLog=17 searchLog=3 minMatch=4` (by `ZSTD_compress2`, or by the CLI with
`--zstd=hlog=18,clog=17,slog=3,mml=4` and `-mzstd:b128`) is 0 / 1 without the option and 1 / 1
with `-cfgzstd:hl18:cl17:sl3:mm4`. `b` and `x` have no use in ytool: `b` is already `-mzstd:b<size>`
and ytool loads one libzstd. 0.9.9 cannot be compared on these frames: under wine it processes 0
of every zstd frame, plain levels included.

**ytool**: `-cfglz4` since 2026-11-26, same keys. `x`, `b` and `ac` are what `-mlz4:s`, `:b` and
`:a` already were (they win over them when both are given); `ds` and `af` are stored in each lz4f
stream (Option bits 7 and 8), so decode needs no option. `le` is accepted and does nothing:
`LZ4_compressHC2` is `LZ4_compress_HC` with the bound as capacity, the same bytes. Measured: an
lz4f frame at level 12 with favorDecSpeed=1 is 0 / 1 without the option and 1 / 1 with
`-cfglz4:ds1`; a raw block at acceleration 8 is 0 / 1 with `-mlz4:s64kb` and 1 / 1 with
`-mlz4 -cfglz4:x64kb:ac8`. `af` changes nothing in either program: `LZ4F_compressFrame` sets
autoFlush to 1 itself.

## `-b` (brute)

Not a command: `brute` appears only in the help's command list. The feature is the precomp
option `-b`, parsed in precomp's `Parse`:

- `-b` alone, or `-b` and a value (`-b5p`, `-b0.1:n3`): `-bar` and `-bd…` are other options. The
  value is `[expr][:n<count>][:s<size>]`. `expr` goes through the expression parser after `KB`/
  `MB`/`GB`/`K`/`M`/`G` become `* 1024^n` and `p` becomes `%`, floored at 0: how much of each
  codec's candidate list to try, a fraction or, above 1, a count (global `0x140362f10`, default
  0.05). `n`: matches per stream before stopping (`0x140362f14`, default 5). `s`: the largest
  stream to search, a size (`0x140362f18`, default MaxInt).
- With `-b` on, the codecs that have a brute search **do not process anything**: every stream
  (up to `s`) is searched instead and stays raw, so the run ends with `Streams: 0 / N`. The
  search tries the candidates in order (the list is not shuffled), on all threads, until `n`
  of them rebuilt the stream byte for byte; each match adds 1 to its command line's count.
- At the end each unit that searched prints

```
Possible parameters:

-mlz4f:l0 -cfglz4af0:ds0 [5]

```

one line per command line, with how many matches it had; or `No possible parameters match`.
The user then runs precomp with that line.

The lz4 unit (`0x1402a4580`, `0x1402a4680`, worker at `0x1402a6e50`):

- `lz4`: accelerations 2 to 65537, of which the factor picks how many from the start (5% =
  3277, so 2 to 3278), each with `LZ4_compress_fast`. Printed as `-cfglz4ac<n>`.
- `lz4f`: meant to be levels 12 down to 1, each with (autoFlush, favorDecSpeed) = (0,1), (1,0),
  (1,1): 36 entries, counted by a first loop. The loop that fills them stops after level 12, so
  33 of the 36 stay level 0 with both off. That is the `-mlz4f:l0 -cfglz4af0:ds0 [5]` above: one
  stream matched five identical entries (level 0 is lz4's default fast mode). Printed as
  `-mlz4f:l<n> -cfglz4af<n>:ds<n>`.
- `lz4hc`: no brute search.

Oodle has its own list (`0x1402b62cd`). zlib has none.

The zstd unit (list built at `0x1402acca0`, worker at `0x1402aece0`):

- Every combination of `wl` 14..27, `hl` 1..27, `cl` 12..25, `sl` 1..13, `mm` 3..7, `tl` in
  {0, 1, 2, 4, 8, 12, 16, 32, 48, 64, 128, 256, 512, 999, 1024} and `st` (strategy) 1..9, nested in
  that order with `st` innermost: **46,437,300 candidates**, kept as 28-byte records (1.3 GB).
- `RandSeed := 12911`, then a Fisher-Yates shuffle of their indices with Delphi's `Random`; the
  first `BruteCount` of the shuffled list are tried (5%: 2,321,865).
- Each try: `ZSTD_CCtx_reset(parameters)`, the seven values set as parameters 101..107 (no level;
  an out-of-range value such as `hl` 1..5 is refused by zstd and stays at its default), then
  `ZSTD_compress2`; a match is the same size and bytes. A near match within `-df` can also count.
- Printed as `-cfgzstdwl#:hl#:cl#:sl#:mm#:tl#:st#`; the line is a valid `-cfgzstd`. Measured: on
a plain lz4 1.9.4 frame `-b` printed the line above; on fast frames with linked blocks it found
nothing; on a 175 KB zstd file it ran for over 10 minutes.

**ytool**: `-b` since 2026-11-26 for lz4 and lz4f, with the same syntax, defaults, candidate
order and output. Differences:
- lz4f tries the 36 combinations 0.9.9 meant to, not 3 plus 33 copies of level 0.
- Candidates of one stream are tried on that stream's thread; streams still run in parallel.
- The lines are printed most frequent first. In 0.9.9 the order is that of its dictionary.
- The list is printed after the last stats block. Printed before it, the block's redraw wrote
  over it.
- An acceleration above 127 (what `-b` finds, and what `-cfglz4ac`/`-mlz4:a` take) is kept in the
  stream's `Resource`; the Option bits that held it go up to 127, so a larger value used to be cut.

**ytool, zstd** (0.9.9b): the same 46,437,300 candidates in the same shuffled order (the
indices only: 186 MB), the same count, the same lines. Differences:
- **Faster, same result.** Candidates are grouped by the parameters zstd really uses, which
  libzstd's own `ZSTD_getCParamsFromCCtxParams` resolves (an out-of-range `hl`, a window larger
  than the stream...), plus the values zstd 1.6.0's sources show unread for a strategy (`cl`/`sl`
  for fast, `sl`/`tl` for dfast, `tl` for greedy to btlazy2, `cl` with the row matchfinder):
  each group is compressed once. Checked: 831 pairs differing only in such a value, and 300 pairs
  sharing a group, gave identical output. And a stream's candidates run on all the threads.
  Measured with 32 threads on 64 cores: a 195 KB stream, 5 matches in 14 s; a 39 KB stream with
  no match, the whole 5% in 49 s (190 s without the grouping). 0.9.9 took over 10 minutes on
  175 KB.
- The frame's checksum and content-size flags are set as the frame has them; 0.9.9 keeps the
  defaults, so it never matches a frame with a checksum.
- Only exact matches count (no `-df` near matches).
- zstd refuses a destination of exactly the frame's size, so each try gets the worst-case bound.

Measured: a raw block at acceleration 8 gives `-cfglz4ac8 [1]`; one at acceleration 150 gives
`-cfglz4ac150 [1]`, and `-mlz4 -cfglz4:x64kb:ac150` then processes it, 0 / 1 → 1 / 1, decode exact;
the lz4f frame at level 12 with favorDecSpeed gives `-mlz4f:l12 -cfglz4af0:ds1 [1]` (and
`af1:ds1`, the same bytes, since autoFlush changes nothing in `LZ4F_compressFrame`). A zstd frame
written with candidate 1 of the shuffled list (`wl23 hl27 cl16 sl8 mm4 tl1 st8`, no level) gives
`-cfgzstdwl23:hl27:cl16:sl8:mm4:tl1:st8 [1]` first, and that line in `-cfgzstd` processes it, 1 / 1,
decode exact. Oodle has no brute mode.

## zipcrypto

The fourth codec of the crypto unit, after `xor`, `aes` and `rc4` (its name follows them in
the binary). Like them it works on a stream a plugin marks, with the key as a resource
(`Codec=zipcrypto:key.file` in an INI plugin). It is PKZIP's traditional encryption
(APPNOTE 6.1) over the whole stream, its 12-byte header included, so decrypt and encrypt
give back the same bytes.

**ytool**: since 2026-11-25, codec number 3 (the next free one). Checked on an entry `zip -P`
encrypted: zipcrypto decrypts it, and at `-d1` preflate rebuilds the Info-ZIP deflate
inside, 2 / 2 streams, bit-exact; after xz the file is 37,060 bytes instead of 45,584. The
regression suite has a case with zlib deflate inside.
