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
