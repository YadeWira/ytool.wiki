# Releases and Downloads

All releases are on the [GitHub Releases page](https://github.com/YadeWira/ytool/releases).

## Current release: `v0.9.8` (pre-release)

> **The source has moved past the release.** `v0.9.8`'s binaries were built from commit
> `02fbc91`. Work merged since then — the `XTP1` container with per-stream integrity
> checks, the `-mzstd` and `-mlz4f` fixes, `-pa`, repeatable `-lz4`/`-zstd` — is in the
> source but **not** in any published binary yet. Note that `XTP1` is not
> backward-compatible: a build from current source cannot read `.ytp` files written by
> `v0.9.8`, and `v0.9.8` cannot read its files. See
> [Precomp File Format](Precomp-File-Format).


Three assets (linux-x64/windows-x64 last rebuilt after the `CPU64BITS`→`CPU64`
fix, windows-x86 added once the full 32-bit plugin set was built and verified
— see
[Changelog](Changelog#cpu64bits--cpu64-a-latent-bug-on-every-64-bit-build-found-while-porting-to-i386)):

- **`ytool-linux-x64.tar.gz`** — the `ytool` binary + every buildable plugin `.so`
  (including `libpackpng.so`, `liblz4.so`, `libzstd.so`). No srep: see
  [srep-builds](https://github.com/YadeWira/srep-builds).
- **`ytool-windows-x64.zip`** — `ytool.exe` + every buildable plugin `.dll` (including
  `packpng.dll`, `liblz4.dll`, `libzstd.dll`) + `zlib1.dll`. No srep.
- **`ytool-windows-x86.zip`** — 32-bit (i386-win32) equivalent of the above, same
  contents, targets Windows 7 SP1 x86 and later (also runs under WOW64 on any
  64-bit Windows). `libFLAC_dynamic.dll` was rebuilt with `-static-libgcc`
  after the original asset shipped with a version that failed to load at all
  (missing `libgcc_s_dw2-1.dll` dependency) — see
  [Fixed since this page was first written](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written).
  Every codec is now verified bit-exact against the 64-bit build (genuinely
  compressing, not falling back), including `-mzlib -dd1` (external dedup),
  after migrating the underlying tool from `Intensity/srep` to
  [omega-srep](https://github.com/YadeWira/omega-srep) and, during that
  migration, finding and fixing a real cross-architecture decode bug upstream
  (a GCC strict-aliasing miscompile in VMAC's 32-bit fallback); see
  [Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written).
  **Note**: `.ytp` files made with `-dd1` before this migration cannot be
  decoded by the updated binaries (omega-srep's on-disk format is a
  deliberate clean break from upstream srep).

**Windows x86 antivirus false positives**: upstream xtool's own author reported
recurring false-positive malware flags from AV scanners (and Patreon's own
attachment scanning) specifically targeting 32-bit Windows binaries — same
pattern for xtool's `.cls` files — with no known functional issue behind it.
No confirmed report of this against `ytool-windows-x86.zip` specifically, but
given the shared toolchain lineage, treat it as a real possibility: prefer the
x64 build where a target machine supports it, and don't be alarmed by an x86
AV flag without other corroborating evidence.

None include Oodle (never shipped, proprietary) or `jojpeg` (no known source) —
see [Known Issues & Limitations](Known-Issues-and-Limitations#unavailable-codecs).

### Verification

All three archives were independently tested with real bit-exact round-trips
(`precomp` then `decode`, byte-compared against the original) for every codec
listed in [Codec Reference](Codec-Reference) — the Windows builds specifically
on an actual Windows VM (windows-x86 via WOW64), not just cross-compiled and
assumed to work. For windows-x86 specifically, verification means a real
cross-architecture round-trip: encoding with the already-shipped 64-bit build,
decoding with the 32-bit one, byte-compared.

**What "verified" means in this wiki, corrected.** This paragraph used to end:
*"'Verified' in this wiki always means this, not 'it compiled.'"* — defining verification
as a bit-exact round-trip, for every checkmark on every page. That definition is not
enough, and it failed in practice. A codec that cannot reproduce a stream stores it
literally, and a literal store round-trips perfectly, so **a codec that does nothing passes
a round-trip test**. `-mzstd` was "verified" under this definition while detecting every
CLI-written frame and processing none.

"Verified" now means two things: the round-trip is bit-exact, **and** the codec actually
engaged — it processed streams, checked in the test suite by a minimum per codec, and in a
packaged release by comparing each codec's output size against what a literal store would
produce. Checkmarks older than that correction were earned by round-trip alone; the ones
that turned out wrong are corrected on their pages.

## Choosing a build

Prebuilt binaries above are the fastest way to get running. If you need to build from
source (a different architecture, or to audit exactly what's in the binary yourself),
see [Installation and Building](Installation-and-Building).

## Version numbering

Version numbers track xtool's own (closed-source) releases: `v0.9.7` and `v0.9.8` match
the xtool versions this recreation had caught up to. That is now a decision, not an open
question: `ytool` follows xtool's published changes as closely as an open build allows,
currently working through `0.9.9` — see [Changelog](Changelog) for what is recreated,
what is pending, and what is out of scope by design.
