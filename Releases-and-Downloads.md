# Releases and Downloads

All releases are on the [GitHub Releases page](https://github.com/YadeWira/ytool/releases).

## Current release: `v0.9.7` (pre-release)

Three assets (linux-x64/windows-x64 last rebuilt after the `CPU64BITS`→`CPU64`
fix, windows-x86 added once the full 32-bit plugin set was built and verified
— see
[Changelog](Changelog#cpu64bits--cpu64-a-latent-bug-on-every-64-bit-build-found-while-porting-to-i386)):

- **`ytool-linux-x64.tar.gz`** — the `ytool` binary + every buildable plugin `.so`
  (including `libpackpng.so`) + `srep64`.
- **`ytool-windows-x64.zip`** — `ytool.exe` + every buildable plugin `.dll` (including
  `packpng.dll`) + `srep.exe` + `zlib1.dll`.
- **`ytool-windows-x86.zip`** — 32-bit (i386-win32) equivalent of the above, same
  contents, targets Windows 7 SP1 x86 and later (also runs under WOW64 on any
  64-bit Windows). `libFLAC_dynamic.dll` was rebuilt with `-static-libgcc`
  after the original asset shipped with a version that failed to load at all
  (missing `libgcc_s_dw2-1.dll` dependency) — see
  [Fixed since this page was first written](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written).
  Every codec is now verified bit-exact against the 64-bit build (genuinely
  compressing, not falling back), **except** `-mzlib -dd1` (external dedup via
  `srep`), which has a confirmed cross-architecture bug — don't mix a
  64-bit-encoded and 32-bit-decoded (or vice versa) `.pmp` using that option;
  see [Known Issues & Limitations](Known-Issues-and-Limitations#-mzlib--dd1-external-dedup-via-srep-cross-architecture-failures-newly-found).

None include Oodle (never shipped, proprietary) or `jojpeg` (no known source) —
see [Known Issues & Limitations](Known-Issues-and-Limitations#unavailable-codecs).

### Verification

All three archives were independently tested with real bit-exact round-trips
(`precomp` then `decode`, byte-compared against the original) for every codec
listed in [Codec Reference](Codec-Reference) — the Windows builds specifically
on an actual Windows VM (windows-x86 via WOW64), not just cross-compiled and
assumed to work. For windows-x86 specifically, verification means a real
cross-architecture round-trip: encoding with the already-shipped 64-bit build,
decoding with the 32-bit one, byte-compared. "Verified" in this wiki always
means this, not "it compiled."

## Choosing a build

Prebuilt binaries above are the fastest way to get running. If you need to build from
source (a different architecture, or to audit exactly what's in the binary yourself),
see [Installation and Building](Installation-and-Building).

## Version numbering

`v0.9.7` matches the version number xtool's own (closed-source) changelog was on when
this recreation caught up to it — see [Changelog](Changelog) for exactly what `0.9.7`
recreates. Whether future `ytool` releases continue tracking any further xtool version
numbers, or move to independent versioning, isn't decided yet.
