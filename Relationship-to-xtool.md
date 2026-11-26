# Relationship to xtool

## What xtool is

**xtool** is a data precompressor written by
[Razor12911](https://github.com/Razor12911), originally in Delphi, Windows-only. It
detects embedded compressed streams (zlib, JPEG, audio, etc.) inside arbitrary files,
decompresses them, and re-compresses the raw form more effectively — the same core
idea `ytool` implements. `ytool` is an **in-place refactor** of xtool's own last
open-source source snapshot, not a clean-room reimplementation from a spec — the two
repos share direct lineage (this repo's git history still carries a remote pointing at
the original `Razor12911/xtool`).

## Project history

xtool's own `changes.txt` (380 lines, carried into this repo verbatim as project
history) goes back to 2008:

- **`2008_R1` (0.2.1)** — initial release.
- **`2008_R2` (0.2.2)** — added stream deduplication, a stream database, and (per the
  changelog's own words) "grittibanzli (also handles deflate stream but slow af)" —
  the earliest deflate-alternative codec, later removed (see below). A vendored copy of
  grittibanzli used to sit in `contrib/grittibanzli/` in this repo, never wired into
  `ytool.dpr`; it has since been deleted as dead weight.
- **`ES_R23` (0.4.0)** — **"project made open source"** (xtool's own changelog text) —
  also added external-executable support and the `generate` database feature (see
  [Legacy Toolkit](Legacy-Toolkit)).
- **`ES_R34` (0.5.3)** — removed the grittibanzli codec ("since nobody uses it").
- **`ES_R35` (0.6.0)** — added WAV/JPEG stream detectors and the `packjpg`, `brunsli`,
  `jojpeg`, `flac` codecs. `ytool` still carries the detectors, `brunsli` and `flac`;
  since 0.9.9a `packjpg` is replaced by `pja` (PJA, packJPG's successor) and `jojpeg`
  is removed (see [Codec Reference](Codec-Reference)).
- **`ES_R45` (0.7.0)** — replaced the memory manager with FastMM4-AVX for better
  multi-threaded scaling (see
  [Licensing & Third-Party Attribution](Licensing-and-Third-Party-Attribution) for
  where that dependency stands in `ytool` today — it was vendored but disabled by
  default, and has since been removed entirely).
- **`ES_R54` (0.7.9)** — the **last open-source release**. This is exactly where
  `ytool` starts from.

## Why ytool exists

After `0.7.9`, xtool's author closed the source again but kept publishing per-version
release notes publicly (no code). `ytool` picks up from the last open `0.7.9`
snapshot and recreates the *intent* of those published notes — through `0.9.8`, and
currently working through `0.9.9` — using only open-source libraries. See
[Changelog](Changelog) for exactly what was recreated, what was found to already be
sufficient without a code change, and what's genuinely not possible in an open build
(proprietary dependencies with no open equivalent).

For `0.9.9` the binary itself was available, which helped where the release notes are
terse: flag names that the notes only sketch (`-cfg[codec]…`) were read out of the
executable's strings. What those flags *mean* still could not be read — xtool's status and
help output go straight to the console and cannot be captured through a redirect, even on
real Windows — so where this project relies on that, it says it is inferring.

## The rename

The binary and project were renamed `xtool` → `ytool` (source files, the runtime
banner, every CLI usage string). MIT doesn't require preserving the original project
*name* — only the copyright and permission notice, which stays fully intact:
`LICENSE`, the MIT header embedded at the top of `ytool.dpr` itself, and the runtime
banner ("ytool - open-source recreation of xtool by Razor12911") all continue to
credit the original author.

## Non-affiliation

`ytool` is an independent community continuation. It is **not affiliated with or
endorsed by** Razor12911 or any official xtool project.
