# Frequently Asked Questions

## Is ytool affiliated with or endorsed by xtool's author?

No. `ytool` is an independent community continuation of xtool's last open-source
release (`0.7.9`). See [Relationship to xtool](Relationship-to-xtool).

## Why was it renamed from xtool to ytool?

MIT licensing doesn't require preserving the original project name, only the
copyright/permission notice — which stays fully intact (see
[Relationship to xtool](Relationship-to-xtool#the-rename)). The rename gives this
independent continuation its own identity, distinct from the closed-source project it
started from.

## Can I use my own Oodle library with ytool?

If you already legally possess an `oo2core`/`oo2ext` DLL/`.so` (e.g. extracted from a
game or SDK you own), yes — `ytool` never ships one itself, but the loader is open and
ready. See [Codec Plugin System](Codec-Plugin-System#oodle-as-the-dormant-by-design-case-study).

## Why does `replace` sometimes exit with code 2 instead of 0?

This is a known, unresolved issue — see
[Legacy Toolkit](Legacy-Toolkit#replace-unreliable--disclosed-not-fixed). It wasn't
investigated to a root cause; the most likely explanation is a latent concurrency bug
in that ~15-year-old legacy code path.

## Will TAK support ever be added?

No — this isn't a "not yet," it's a hard no. No open-source TAK **encoder** exists
anywhere (only a reverse-engineered decoder), and `ytool`'s reversibility contract
requires re-encoding to verify every stream. See
[Known Issues & Limitations](Known-Issues-and-Limitations#unavailable-codecs).

## What platforms does ytool support?

Linux and Windows, x86-64, plus 32-bit Windows. Verified on both, including on an actual
Windows VM rather than just cross-compiled — where "verified" means a bit-exact round-trip
*and* evidence that each codec actually processed streams, since a round-trip alone passes
even when a codec silently stores everything literally. See
[Releases & Downloads](Releases-and-Downloads#verification).

## How do I report a bug?

[GitHub Issues](https://github.com/YadeWira/ytool/issues) — Discussions isn't enabled
on this repo.
