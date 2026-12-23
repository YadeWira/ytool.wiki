# ytool

**ytool** is an open-source recreation of **xtool**, the data precompressor originally
written by [Razor12911](https://github.com/Razor12911). It's an in-place refactor of
xtool's last open-source snapshot (`0.7.9` / `ES_R54`), migrated from Delphi to **Free
Pascal (FPC 3.2.2, `{$mode delphi}`)**, running natively on **Linux and Windows**.

A precompressor scans a file for embedded compressed/encoded streams (zlib, JPEG,
FLAC/WAV, LZ4, ...), decompresses them to their raw form, and re-compresses that
raw form with a stronger general-purpose compressor. The result is a smaller archive
than running a plain compressor over the original file, and `decode` reverses the whole
pipeline back to the exact original bytes.

> **The one invariant that matters: `decode(precomp(x)) == x`, always, bit-exact.**
> Every codec verifies its own round-trip before trusting a precompressed stream; on
> any failure the stream falls back to being stored literally. Since the `XTP1`
> container, decode also checks every restored stream against a stored digest. See
> [Reversibility & Fallback Contract](Reversibility-and-Fallback-Contract) for the
> mechanism — including why that same literal fallback means a round-trip test alone
> cannot tell a working codec from a dead one.

For the quick-start build/usage commands, see the
[repo README](https://github.com/YadeWira/ytool/blob/fpc-migration/README.md) — this
wiki goes deeper: full CLI reference, per-codec verification detail, on-disk format
internals, build-script rationale, and project history. The longer notes the README
used to carry (before it was cut short in 0.9.9a) are kept verbatim in
[Project Notes](Project-Notes).

## At a glance

| | Linux | Windows |
|---|---|---|
| Core codecs (zlib, LZ4, Zstandard, LZO, JPEG/JPEG 2000, WAV) | ✅ | ✅ |
| Dedup, in-memory (`-dd`) | ✅ | ✅ |
| Dedup, external (`-dd<N>`, srep) | ✅ | ✅ |
| Oodle | 🔒 dormant without your own `oo2core`/`oo2ext` | same |
| TAK | ❌ no open-source encoder exists | same |
| `jojpeg`, `reflate` | removed in 0.9.9a (no source / closed DLLs) | same |
| `packpng`, `packmp3` | removed in 0.9.9a (successors: `ppa` since 0.9.9s, `pmpa` since 0.9.9v) | same |

Full detail: [Codec Reference](Codec-Reference).

**The pack family**: [PJA](https://github.com/YadeWira/PJA) (`-mpja`),
[PPA](https://github.com/YadeWira/PPA) (`-mppa`), [PMPA](https://github.com/YadeWira/PMPA)
(`-mpmpa`) and [POA](https://github.com/YadeWira/POA) (`-mfsb`, for FMOD banks; `-mpoa`, for `.flac` files) are already here,
the first of a new family of recompressors by YadeWira. The others join ytool as each reaches a
stable release: [PRA](https://github.com/YadeWira/PRA) (raster: PNM, BMP, TIFF, PSD, HDR;
successor of packPNM), [PAIA](https://github.com/YadeWira/PAIA) (animated: GIF, WebP,
FLI/FLC, ANI), POA for Ogg files (Vorbis, Opus, FLAC, Speex,
Theora) and [PDA](https://github.com/YadeWira/PDA) (documents: PDF, Office,
OpenDocument, EPUB, CHM).

## Wiki map

- **Getting Started** — [build instructions](Installation-and-Building) beyond the
  README's copy-paste block: the *why* behind every build-script gotcha.
- **Reference** — the [full CLI](CLI-Reference) for all 9 subcommands, a
  [per-codec deep dive](Codec-Reference), the [on-disk file format](Precomp-File-Format),
  and honest documentation of the [legacy find/erase/replace toolkit](Legacy-Toolkit)'s
  real verification status.
- **Architecture** — [how the codebase is organized](Architecture-Overview), the
  [reversibility mechanism](Reversibility-and-Fallback-Contract), the
  [plugin-loading system](Codec-Plugin-System), [build-script internals](Build-System-Internals),
  and the [test suite](Testing-and-Regression-Suite).
- **Project History** — [ytool's relationship to xtool](Relationship-to-xtool), the
  [changelog](Changelog) of what's been recreated, a single
  [known-issues list](Known-Issues-and-Limitations), an [FAQ](FAQ),
  [what's in each release](Releases-and-Downloads), and the old README's
  [Project Notes](Project-Notes) (archived as it was).
- **Contributing** — [how to build and test a change](Contributing), and the
  [third-party license table](Licensing-and-Third-Party-Attribution) for every vendored
  dependency.

## Project status

Current release: **v0.9.8**; the source is working through xtool **0.9.9** and has
moved past the release (see [Releases & Downloads](Releases-and-Downloads) — the current
source writes an incompatible `.ytp` format). Prebuilt binaries for Linux and Windows are on
the [Releases page](https://github.com/YadeWira/ytool/releases) — see
[Releases & Downloads](Releases-and-Downloads) for exactly what's included and how it
was verified.

## Getting help

Bug reports and questions: [GitHub Issues](https://github.com/YadeWira/ytool/issues)
(Discussions is not enabled on this repo). Check the [FAQ](FAQ) and
[Known Issues](Known-Issues-and-Limitations) first.

---
*ytool is an independent community continuation, not affiliated with or endorsed by the
original xtool author.*
