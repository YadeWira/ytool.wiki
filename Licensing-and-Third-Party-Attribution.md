# Licensing and Third-Party Attribution

## ytool itself

MIT License:

```
Copyright (c) 2016-2023 Razor12911
```

The copyright holder named is xtool's original author — `ytool` is an in-place refactor
of his last open-source snapshot, not a from-scratch work; see
[Relationship to xtool](Relationship-to-xtool). MIT requires keeping this notice intact
in copies/substantial portions of the software, which is why it's preserved verbatim in
`LICENSE`, the `ytool.dpr` header, and the runtime banner.

## Vendored / linked third-party components

Everything below lives in `contrib/` or is loaded as an external library at runtime.
License info is what's actually embedded in the vendored copy in this repo — where a
component doesn't carry its own license text or header, that's stated rather than
guessed.

| Component | What it's for | License |
|---|---|---|
| zlib | deflate codec, system library fallback | zlib License (upstream, not vendored) |
| [preflate](https://github.com/deus-libri/preflate) | zlib/deflate stream re-encoding | Apache License 2.0 (`contrib/preflate/preflate.h` header) |
| [packJPG](https://github.com/YadeWira/packJPG) | JPEG recompression | External plugin, not vendored — **this is the `ytool` author's own fork (v4.0e)**, not the original [packjpg.encode.su](http://packjpg.encode.su) release; built by `contrib/build-plugins-linux.sh`/`-windows.sh` from that fork's own `LICENSE`: **GNU LGPL v3** |
| brunsli | JPEG recompression (alternative) | External plugin, not vendored — Apache 2.0 upstream |
| [packMP3](https://github.com/packjpg/packMP3) | MP3 recompression | External plugin, not vendored — the **original upstream** project (v1.0g), not a fork, unlike packJPG above |
| [packPNG](https://github.com/YadeWira/packPNG) | PNG/APNG/JNG recompression (`-mpackpng`) | External plugin, not vendored — also the `ytool` author's own project (sibling repo, not a fork of anything); MIT License (`LICENSE`, Copyright 2025 Yade Bravo/YadeWira) — but internally links vendored kanzi-cpp/preflate-rs/packJPG under **their own** licenses (not audited here, see that repo directly) |
| FLAC / libFLAC | lossless audio codec | BSD-style (upstream, not vendored) |
| WavPack / libwavpack | lossless audio codec | BSD-style (upstream, not vendored) |
| LZ4 (native) + [LZ4Delphi](https://github.com/YWtheGod/LZ4Delphi) bindings | fast LZ codec | LZ4 itself is BSD 2-Clause upstream; the `contrib/LZ4Delphi` Pascal bindings carry no license header of their own in this repo |
| Zstandard (native) + [ZSTD4Delphi](https://github.com/YWtheGod/ZSTD4Delphi) bindings | zstd codec | Zstandard itself is BSD/GPLv2 dual-licensed upstream; `contrib/ZSTD4Delphi` bindings carry no license header of their own in this repo |
| [XXHASH4Delphi](https://github.com/YWtheGod/XXHASH4Delphi) | xxHash bindings (used by dedup) | xxHash itself is BSD 2-Clause upstream; `contrib/XXHASH4Delphi` bindings carry no license header of their own in this repo |
| LZO | LZO codec family | External plugin, GPL upstream (LZO itself), not vendored |
| fast-lzma2 | LZMA2 codec | External plugin, not vendored — public domain upstream |
| [omega-srep](https://github.com/YadeWira/omega-srep) (was [Intensity/srep](https://github.com/Intensity/srep)) | external dedup (`-dd<N>`) | External plugin, built from source, not vendored; no explicit license file found in either repo (same as upstream srep). Migrated to omega-srep for active maintenance; a cross-arch decode bug (a GCC strict-aliasing miscompile in VMAC's 32-bit fallback, isolated entirely outside ytool) surfaced and was fixed upstream during this migration — see [Known Issues & Limitations](Known-Issues-and-Limitations#fixed-since-this-page-was-first-written). The Windows threading shim ytool used to add for the old dependency (`contrib/srep-win32/`) is gone — omega-srep ships its own |
| [grittibanzli](https://github.com/mkirchner/grittibanzli) | vendored but **not built** — see [Relationship to xtool](Relationship-to-xtool#project-history) | Apache License 2.0 (`contrib/grittibanzli/LICENSE`) |
| [mORMot](https://github.com/synopse/mORMot) | framework utilities used internally | MPL 1.1 / GPL 2.0 / LGPL 2.1 tri-license (per `contrib/mORMot/SynCommons.pas` header) — you may use it under any one of the three |
| [Delphi_MemoryModule](https://github.com/Fr0sT-Brutal/Delphi_MemoryModule) | in-memory DLL loading | MPL 2.0 (original C code by Joachim Bauch, per header in `contrib/Delphi_MemoryModule/MemoryModule.pas`); the Delphi translation itself is credited to Fr0sT but carries no separate license grant of its own in this repo |
| [ParseExpression](http://www.dataloy.ro or similar, by Egbert van Nes) | expression parser (`-c#`/`-dm#` size expressions) | "Freeware with source" per `contrib/ParseExpression/readme.txt` — not an OSI-approved license, but source is freely distributable per the author's own terms |
| [FastMM4-AVX](https://github.com/maximmasiutin/FastMM4-AVX) | alternative memory manager | Dual GPL / LGPL (`contrib/FastMM4-AVX/license_gpl.txt`, `license_lgpl.txt`) — **but not compiled into the default build**: `ytool.dpr` has `{.$DEFINE UseFastMM}` (the leading `.` disables the define in FPC/Delphi conditional syntax), so this dependency doesn't apply to the binaries in [Releases and Downloads](Releases-and-Downloads) as shipped |

## Copyleft components: FastMM4-AVX and packJPG

Two components above carry copyleft licenses (GPL/LGPL), which matters for anyone
redistributing a build:

- **FastMM4-AVX** (GPL/LGPL dual): not compiled into the default build at all —
  `ytool.dpr` has `{.$DEFINE UseFastMM}` disabled — so the shipped binary has no
  entanglement with it unless you deliberately flip that define yourself.
- **packJPG fork** (LGPL v3): this one **is** shipped by default (`libpackjpg.so`/
  `packjpg_dll.dll` in the release archives). LGPL's design intent is specifically to
  permit this: `ytool` loads it as a separate shared library at runtime (`dlopen`/
  `LoadLibrary` via `imports/PackJPGDLL.pas`), not statically linked into the main
  binary — dynamic linking to an LGPL library doesn't turn the calling program into a
  "combined work" under LGPL's own terms, unlike static linking would. The `.so`/`.dll`
  itself remains under LGPL v3 and is redistributed as its own file, unmodified from
  the fork's build.
