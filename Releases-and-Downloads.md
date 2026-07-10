# Releases and Downloads

All releases are on the [GitHub Releases page](https://github.com/YadeWira/ytool/releases).

## Current release: `v0.9.7` (pre-release)

Two assets (last rebuilt after the `CPU64BITS`→`CPU64` fix — see
[Changelog](Changelog#cpu64bits--cpu64-a-latent-bug-on-every-64-bit-build-found-while-porting-to-i386)):

- **`ytool-linux-x64.tar.gz`** — the `ytool` binary + every buildable plugin `.so`
  (including `libpackpng.so`) + `srep64`.
- **`ytool-windows-x64.zip`** — `ytool.exe` + every buildable plugin `.dll` (including
  `packpng.dll`) + `srep.exe` + `zlib1.dll`.

Neither includes Oodle (never shipped, proprietary) or `jojpeg` (no known source) —
see [Known Issues & Limitations](Known-Issues-and-Limitations#unavailable-codecs).

No Windows x86 (32-bit) asset yet, even though the build itself works and is verified
(see [Build System Internals](Build-System-Internals#i386-win32-32-bit-windows)) — it
needs a 32-bit `zlib1.dll` bundled, and nothing currently scripts building or fetching
one for either architecture.

### Verification

Both archives were independently tested with real bit-exact round-trips (`precomp`
then `decode`, byte-compared against the original) for every codec listed in
[Codec Reference](Codec-Reference) — the Windows build specifically on an actual
Windows VM, not just cross-compiled and assumed to work. "Verified" in this wiki always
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
