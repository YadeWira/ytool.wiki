# The Reversibility Contract

## The invariant

> `decode(precomp(x)) == x`, always, bit-exact.

This is the entire point of a precompressor. If it doesn't hold, the tool is worse than
useless — it silently corrupts data instead of shrinking it. Every design decision in
this codebase (the literal-fallback path, the reassign/transfer chain, the
`NOVERIFY`/`-s` flag's explicit opt-out warning) exists to protect this one property.

## Enforcement point: `Process()`

The guarantee isn't "trust the codec, hope it's right" — each codec's own `Process`
implementation is required to **verify its own round-trip before claiming success**.
The clearest worked example is `PrecompZLib.ZlibProcess`: after recompressing a
candidate deflate stream, it does

```pascal
Verified := CompareMem(PByte(OldInput) + ZStream^.total_out - Res2, Buffer, Res2);
if not Verified then
  break;
```

comparing the recompressed bytes against the original input, chunk by chunk, and only
returns `Result := True` (that this stream is safe to store precompressed) if
every chunk matched **and** the deflate stream terminated cleanly. The PNG path in the
same file is even more direct — it decodes the candidate PNG and does one final
`Result := CompareMem(OldInput, Buffer, StreamInfo^.OldSize)` over the whole thing.
Every other codec follows the same pattern: verify inside `Process`, not after the
fact.

`PrecompMain.pas`'s `Process` dispatcher wraps every codec call in a `try/except`
that catches any exception and turns it into `Result := False` — a codec throwing an
error is treated exactly the same as a codec that ran cleanly but failed its own
verify.

## The other half: `Restore()`

`Process` verifies at encode time, when the original stream is in hand. `Restore` runs
at decode time, where it is **rebuilding** that original — so it has nothing to compare
the result against unless something was stored. Until the `XTP1` format, nothing was:
the three codecs with a level search accepted a restored stream with one line,
`if Res1 = StreamInfo.OldSize then` (`PrecompZSTD.pas`, `PrecompLZ4.pas`,
`PrecompLZMA.pas`) — **size only**.

That made the invariant hold only for an intact file. A corrupted `.ytp` broke it
silently: 40 of 40 single-byte flips decoded with exit 0 and produced wrong data. The
encode-side digest that would have caught it already existed and was simply never
written out.

`XTP1` stores it in `TStreamHeader` and the decode driver checks each restored stream
against it, raising a distinct error (`SPrecompError4`, "checksum mismatch") rather
than the codec-failure one, since the two point at different causes. The check lives in
the driver, not in `Restore`: `_StrInfo3`, the record codecs receive, is part of the
plugin ABI, and changing it would break external codecs. Coverage is limited to streams
— see [Precomp File Format](Precomp-File-Format#what-the-checksum-does-not-cover).

## The fallback chain

When a codec's `Process` returns `False` for a detected stream, `ytool` doesn't give up
on the stream — it tries, in order:

1. **Reassign** (`-r<codec>`) — if the user specified a reassign target, try that
   codec instead.
2. **Transfer** — a plugin/codec-requested handoff to a different codec (used
   internally by some codec implementations, not user-facing).
3. **Store literally** — if neither applies (or both also fail), the stream's raw
   bytes are copied through unchanged, with a status flag marking it as
   unprocessed/literal.

Because step 3 always exists as the final fallback, **the container format itself is
always reversible**, even for a stream no available codec can successfully
precompress. A stream only ever gets stored precompressed if some codec's `Process`
actually verified the round-trip; otherwise it falls all the way through to a literal
copy, which is trivially reversible by construction.

### The cost of that guarantee

The same property hides broken codecs. A codec that never manages to reproduce
anything sends every stream down step 3, and the output still round-trips perfectly.
**A round-trip test cannot tell a working codec from a dead one.** Measured: with all
six plugin libraries deleted, the regression suite reported `399 OK, 0 FAIL`; and
`-mzstd` shipped detecting every CLI-written frame and processing none, under a mark
earned by round-trip alone.

So reversibility is necessary and not sufficient. The suite also asserts, per codec, a
minimum number of streams actually *processed* (`CODEC_EXPECT`), and a minimum number
of pipeline stages (`STAGE_EXPECT`) — see
[Testing & Regression Suite](Testing-and-Regression-Suite).

## The opt-out: `-s` / `NOVERIFY`

`precomp -s` ("skip stream verification") disables this self-check for speed, on the
explicit understanding that you're trading away the safety net. This is documented
here rather than glossed over: with `-s`, a codec that *thinks* it succeeded but is
actually wrong could produce a stream that doesn't round-trip. Don't use `-s` unless
you're prepared to independently verify your own output, or you trust the specific
codec involved not to need the check (the source notes one codec index is exempted
from `NOVERIFY` regardless, i.e. always double-checked even with `-s` set).

## Consequences for anyone adding a new codec

A new `TPrecompressor` implementation (see [Architecture Overview](Architecture-Overview#the-tprecompressor-pattern))
**must** perform its own round-trip verification inside `Process`, following the
`ZlibProcess` pattern, before returning success. Skipping this isn't just a style
choice — it's the one thing standing between "precompressor" and "silent data
corruption tool."

Two more things, both learned the hard way:

- **Record every frame parameter you reproduce.** `-mlz4f` and `-mzstd` were both dead
  for real-world files for the same reason: `Scan1` never read the frame descriptor and
  the re-encode used library defaults, which omit the content checksum the CLIs write.
  Whatever the producer chose and the library does not default to has to go into
  `Option` and be applied in **both** `Process` and `Restore`. A half-applied fix is
  worse than none: with `Process` on a new recipe and `Restore` still on the old one,
  the scan reported success and the round-trip returned a different file.
- **Add an engagement assertion with real-world-shaped material**, not just a
  round-trip. Generate test data the way the tools people use generate it — the python
  bindings for lz4 and zstd default to *no* checksum, the CLIs to *with* one, and a
  corpus built on the bindings passed against codecs broken for every real file.
