# Contributing

Minimal process — no invented governance here beyond what actually exists.

## Before submitting a change

1. Build it (Linux and/or Windows) — see [Installation and Building](Installation-and-Building).
2. Run the regression suite:
   ```
   tests/regression.sh
   ```
   See [Testing and Regression Suite](Testing-and-Regression-Suite) for what it covers
   and how to read `NO_BUILD`/`FULL` toggles.
3. If you touched a codec's `Process`/`Restore` pair, confirm the round-trip still
   holds — see [Reversibility and Fallback Contract](Reversibility-and-Fallback-Contract).
   A codec that can't prove `decode(precomp(x))==x` for a stream must fall back, not
   ship a silent corruption.

## What doesn't exist yet

- No CI — nothing runs the regression suite automatically on push or PR. You are the
  CI until that changes.
- No formal review process, style guide, or `CODE_OF_CONDUCT.md` beyond common sense.
- No Discussions (disabled on this repo) — use
  [Issues](https://github.com/YadeWira/ytool/issues) for bugs, questions, and proposals
  alike.

## Where to start

[Known Issues and Limitations](Known-Issues-and-Limitations) lists real open problems
(the `replace` exit-code bug, `generate`'s unidentified consumer) if you want somewhere
concrete to dig in.
