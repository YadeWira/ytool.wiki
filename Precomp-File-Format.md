# Precomp File Format & Decode Dispatch

`decode` is a single command that handles output from several different subcommands.
It does this by reading a 4-byte magic value at the start of the input file and
dispatching to the matching decoder — the file format itself, not the command line,
determines what `decode` does.

## Magic values

| Constant | Hex value | Written by | Read/decoded by |
|---|---|---|---|
| `YTOOL_PRECOMP` | `$304C5458` | `precomp` | `PrecompMain.Decode` |
| `YTOOL_IODEC` | `$314C5458` | `find` / `erase` | `IODecode.Extract` (via `extract`) or `IODecode.Decode` (via `decode`) |
| `YTOOL_EXEC` | `$324C5458` | `execute` | `IOExecute.Decode` (via `decode`) |
| `YTOOL_DB` | `$31445458` | `generate` | (separate format — see below) |

(These constants were renamed `XTOOL_*` → `YTOOL_*` this session as part of the
[xtool→ytool rename](Relationship-to-xtool) — only the Pascal identifier changed, the
hex values themselves are untouched, since they're the actual on-disk format and
changing them would break compatibility with any archive already produced.)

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

## The `.pmp` container (precomp/decode)

The bulk of what `precomp` writes is a stream table: for each detected+precompressed
stream, a header recording its codec index, options, and size, followed by the
precompressed bytes. Any bytes `precomp` didn't recognize as a known stream format are
copied through byte-for-byte ("stored literally"). This literal-fallback path is what
makes the whole container format unconditionally reversible — see
[Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract) for why a
stream ever ends up stored literally instead of precompressed, and how `-r`
(reassign-to-another-codec) fits into that decision.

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
