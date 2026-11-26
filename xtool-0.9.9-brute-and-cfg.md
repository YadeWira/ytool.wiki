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
| `-cfgzstd` | `wl`, `hl`, `cl`, `sl`, `mm`, `b`, `x` | `wl`/`hl`/`cl`/`sl`/`mm` go to `ZSTD_CCtx_setParameter` as windowLog (101), hashLog (102), chainLog (103), searchLog (104), minMatch (105), each only when ≥ 0. |
| `-cfglz4` | `x`, `b`, `ac`, `af`, `ds`, `le` | `af`/`ds` overwrite the frame preferences' autoFlush and favorDecSpeed; `ac` the acceleration of the fast path; `le` a level; `b` the block path; `x` the library (0.9.9 loads several). |
| `-cfgoodle` | `st`, `cl`, `cr`, `ds`, `mm`, `b`, `x` | Oodle's compressor options; not measurable without the library. |

Measured, `-mzlib` on a file with eight zlib streams of mixed strategies (the corpus's
`24_zlib_mixed.bin`): default 5 / 8, `-cfgzlib:st1` 3 / 8, `st2` 1 / 8, `st3` 1 / 8. 0.9.9
uses only the strategy given; it does not try several.

**ytool**: `-cfgzlib:st<n>` since 2026-11-25, with the same results as 0.9.9 row by row. The
strategy is stored in each stream (zlib Option bits 13–14), so decode needs no option and
containers written before have 0 there, the default. `rl` has no use (reflate was removed).
`-cfglz4` and `-cfgoodle` are not implemented.

**ytool**: `-cfgzstd:wl<n>:hl<n>:cl<n>:sl<n>:mm<n>` since 2026-11-26. The values go to
`ZSTD_CCtx_setParameter` on every encode attempt, and are stored in each stream (its
`Resource` field), so decode needs no option. A frame written at level 9 with
`hashLog=18 chainLog=17 searchLog=3 minMatch=4` (by `ZSTD_compress2`, or by the CLI with
`--zstd=hlog=18,clog=17,slog=3,mml=4` and `-mzstd:b128`) is 0 / 1 without the option and 1 / 1
with `-cfgzstd:hl18:cl17:sl3:mm4`. `b` and `x` have no use in ytool: `b` is already `-mzstd:b<size>`
and ytool loads one libzstd. 0.9.9 cannot be compared on these frames: under wine it processes 0
of every zstd frame, plain levels included.

## `-b` (brute)

Not a command: `brute` appears only in the help's command list. The feature is the precomp
option `-b` (global flag at `0x140362f0d`, set in precomp's `Parse`). `-b` alone turns it on;
`-b<value>` takes a size with `KB`/`MB`/`GB` (or `p`, a percentage) and the fields `n` and
`s`. With it, the lz4, zstd and Oodle codecs try parameter combinations on the streams their
normal search cannot rebuild, count which combinations work, and at the end print:

```
Possible parameters:

-mlz4f:l0 -cfglz4af0:ds0 [5]
```

one line per combination, a ready-to-use command line and in brackets how many times it
matched; or `No possible parameters match`. The user then runs precomp with that line. zlib
has no brute mode. Measured: on a plain lz4 1.9.4 frame `-b` printed the line above; on fast
frames with linked blocks it found nothing; on a 175 KB zstd file it ran for over 10 minutes.

**ytool**: not implemented.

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
