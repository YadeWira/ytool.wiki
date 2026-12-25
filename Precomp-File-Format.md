# Precomp File Format & Decode Dispatch

`decode` is a single command that handles output from several different subcommands.
It does this by reading a 4-byte magic value at the start of the input file and
dispatching to the matching decoder — the file format itself, not the command line,
determines what `decode` does.

## Magic values

| Constant | Hex value | ASCII | Written by | Read/decoded by |
|---|---|---|---|---|
| `YTOOL_PRECOMP` | `$31505458` | `XTP1` | `precomp` | `PrecompMain.Decode` |
| `YTOOL_PRECOMP0` | `$304C5458` | `XTL0` | *(older builds)* | not readable — see below |
| `YTOOL_IODEC` | `$314C5458` | `XTL1` | `find` / `erase` | `IODecode.Extract` (via `extract`) or `IODecode.Decode` (via `decode`) |
| `YTOOL_EXEC` | `$324C5458` | `XTL2` | `execute` | `IOExecute.Decode` (via `decode`) |
| `YTOOL_DB` | `$31445458` | `XTD1` | `generate` | (separate format — see below) |

The `XTOOL_*` → `YTOOL_*` rename ([xtool→ytool](Relationship-to-xtool)) changed only the
Pascal identifiers. The precomp magic itself was then changed **on purpose**, from `XTL0`
to `XTP1`, when stream headers gained a checksum (see below). That breaks compatibility in
both directions, and the break is deliberate: an older build reading an `XTP1` file falls
into the `else` of the dispatch `case`, exits 1 with an unknown-magic error, and **leaves
no output file behind** (verified). Without the bump, an older build would have read the
new 30-byte headers as 14-byte ones and failed in a way no user could attribute.

### The last byte of `XTL*` is a type, not a version

It is tempting to read `XTL0` as "format version 0" and bump it to `XTL1`. That would have
been a serious bug: `XTL1` is already `YTOOL_IODEC`, and `XTL2` is `YTOOL_EXEC`. In the
`XTL` series the last byte discriminates **container type**. A new `.ytp` tagged `XTL1`
would have been dispatched to the iodec decoder. The compiler caught it as a duplicate
case label — but only because all three labels happen to share one `case` statement.
Precomp versions therefore use a separate prefix: `XTP` + version digit.

The dispatch itself (`ytool.dpr`, the `decode` command handler) is a straightforward
`case` on the value read from the first 4 bytes of input:

```pascal
Input.ReadBuffer(I, I.Size);
case I of
  YTOOL_PRECOMP: begin ... PrecompMain.Decode ... end;
  YTOOL_IODEC:   begin ... IODecode.Decode    ... end;
  YTOOL_EXEC:    begin ... IOExecute.Decode   ... end;
end;
```

`extract` (the standalone subcommand, distinct from `decode`) reads the same
`YTOOL_IODEC` value directly rather than going through the generic `decode` dispatcher.

## The `.ytp` container (precomp/decode)

`.ytp` is the extension used by convention (it was `.pmp` until 2026-11-26). ytool does not
require or check any extension: it recognizes its files by the magic bytes.

After the magic, a block starts with a stream count and a block size, followed by one
`TStreamHeader` per stream **as a contiguous run** (they are accumulated in a memory stream
and written in one piece, `PrecompMain.pas`), and then the stream data. Any bytes
`precomp` didn't recognize as a known stream format are copied through byte-for-byte
("stored literally"). This literal-fallback path is what makes the container format
unconditionally reversible — see
[Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract).

### `TStreamHeader` (30 bytes, packed)

| Field | Type | Meaning |
|---|---|---|
| `Kind` | Byte | default / extended / nested / duplicated |
| `OldSize` | Integer | size of the original compressed stream |
| `NewSize` | Integer | size of the precompressed data stored for it |
| `Resource` | Integer | codec resource reference |
| `Codec` | Byte | codec index |
| `Option` | Integer | codec-specific bit field (level, frame flags, …) |
| `Checksum` | `XXH128_hash_t` | xxh3_128 of the **original** stream — what decode must rebuild |

`Checksum` is new in `XTP1`. The value was already computed at encode time — over `OldSize`
bytes at the stream's position in the input — and used only to match duplicates in memory.
It was never written out, so the decoder had nothing to compare against and accepted a
restored stream **by size alone**. Measured before the change: 40 of 40 single-byte flips
in a `.ytp` decoded with exit 0 and produced different data.

Decode now hashes each restored stream incrementally, inside the output callbacks
(`PrecompOutput2` / `PrecompOutput3`) — the non-multithreaded path writes restored bytes
straight to the output stream, so they never sit in one buffer that could be hashed
afterwards — and raises on mismatch. Skipped for `DUPLICATED_STREAM` headers, which carry a
zero digest and are copied from an already-verified stream, and at depth > 0, where a nested
stream's bytes are already part of its parent's digest. Cost: 16 bytes per stream, measured
at 0.163% of container size over a 305-stream corpus and 0.663% in the densest case.

### `XTP2`: the literal data too (0.9.9b)

`XTP1`'s per-stream digest left literal passthrough uncovered, and in a file where no codec
matched that is the entire content. `XTP2` ends each block with an **XXH64 of its literal
segments**: each segment's `UI32` length and its bytes, in order, reset at the block's
start. The encoder writes it after the block's last literal segment; the decoder hashes the
same segments as it copies them (`LitCopy`, at the three places literal data is written)
and compares at the block's end (`LitCheck`), with a state per thread **and per depth**,
since a nested stream is decoded in the middle of its parent's block. A mismatch stops the
decode ("literal data of a block does not match its checksum") and the half-written output
is deleted. Cost: 8 bytes per block.

Measured with 0.9.9a (`XTP1`) and with `XTP2`:

| single-byte flips | 0.9.9a: raise | 0.9.9a: pass silently | `XTP2`: raise | `XTP2`: pass silently |
|---|---|---|---|---|
| container with streams (60 flips) | 51 | 9 | 60 | 0 |
| container with no streams, all literal (40) | 0 | 40 | 40 | 0 |

Decode reads both: the magic says which (`XTP1` without the block hash, `XTP2` with it).
Encode writes `XTP2`. The earlier attempts below failed on two points this one handles:
the field sits **after** the block's trailing literal segment (all of `StreamCount`,
`BlockSize`, headers and data come before it), and the hash state is kept per depth.

### Where a file-level digest would go, and why it is not there

Two designs were tried against the real encoder/decoder and reverted; the reasoning is in
[Known Issues](../wiki/Known-Issues-and-Limitations#open-found-in-the-september-2026-cycle).
The part that belongs here is the constraint the layout imposes:

- **A trailer read by seeking is not available.** `TBufferedStream.Seek` is not
  implemented, and `decode`'s input may be stdin or an HTTP URL (`GetInStream`), so the
  decoder cannot jump to the last 16 bytes. A footer at end-of-file must be reached
  sequentially.
- **Sequentially reaching it is also blocked when the body is compressed.** With `-l#` the
  decoder reads the body through `TLZMADecompressStream`, and with `-dd<N>` through a
  `TProcessStream` running the srep helper. Both stop at their own terminator; bytes
  appended after the body do not arrive through that pipe.
- **A header field would need the digest known before the body is written**, which needs
  either a second pass over the input (impossible for stdin) or the ability to seek back
  and patch it (unavailable, same reason as above).

So the only shapes that survive all four constraints are: a per-block field inside the
body (attempt 1), or changing the encoder's ownership contract so a whole-file hash can be
computed over a wrapper stream (attempt 2). Both are more invasive than they look.

## Names in the resource list

Besides the codecs' own resources, the header can hold these, which no codec sees and older versions
ignore: `ytool:folder` (the output is a folder; 1 byte), `ytool:name` (the file's name) and, since 0.9.9ag,
`ytool:size` (two 64-bit integers, little-endian: the bytes precomp read, and the number of files and
empty folders, 0 for a single file).

## Legacy toolkit formats (contrast)

The `YTOOL_IODEC`-tagged format used by `find`/`erase`/`extract` is genuinely different
from the format `generate` produces — they are not interchangeable, despite superficially
similar-sounding purposes:

- **`find`/`erase` → `extract`**: a `TEntryStruct1` record per match — `Filename` (a
  `String[255]`), `Position` (`Int64`), `Size` (`Integer`). `extract` walks these
  records and copies exactly that byte range out of `original_data` into a new file
  named `Filename`. This chain is verified end-to-end, bit-exact.
- **`generate`**: a *different* record type, `TEntryStruct` (`Position: Int64`,
  `OldSize`/`NewSize`/`DepthSize: Integer` — no filename field at all) tagged with
  `YTOOL_DB` (`$31445458`), not `YTOOL_IODEC`. Its real consumer is
  `precompressor/PrecompSearch.pas`, which loads `.xtl`-named files with this exact
  format as a plugin to force a known codec for previously-seen streams — see
  [Legacy Toolkit](Legacy-Toolkit#generate-consumer-identified-precompressorprecompsearchpas)
  for detail.

Do not assume `generate`'s output can be fed into `extract`/`find`/`erase` — they use
incompatible record layouts under different magic tags.
