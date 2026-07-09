# Licensing and Third-Party Attribution

## ytool itself

MIT License:

```
Copyright (c) 2016-2022 Razor12911
```

(See [Known Issues](Known-Issues-and-Limitations#documentationmetadata-inconsistency)
for the `2022` vs `2023` discrepancy between `LICENSE` and the header in `ytool.dpr`.)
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
| packJPG | JPEG recompression | External plugin, not vendored — upstream license per [packjpg.encode.su](http://packjpg.encode.su) |
| brunsli | JPEG recompression (alternative) | External plugin, not vendored — Apache 2.0 upstream |
| packMP3 | MP3 recompression | External plugin, not vendored |
| FLAC / libFLAC | lossless audio codec | BSD-style (upstream, not vendored) |
| WavPack / libwavpack | lossless audio codec | BSD-style (upstream, not vendored) |
| LZ4 (native) + [LZ4Delphi](https://github.com/YWtheGod/LZ4Delphi) bindings | fast LZ codec | LZ4 itself is BSD 2-Clause upstream; the `contrib/LZ4Delphi` Pascal bindings carry no license header of their own in this repo |
| Zstandard (native) + [ZSTD4Delphi](https://github.com/YWtheGod/ZSTD4Delphi) bindings | zstd codec | Zstandard itself is BSD/GPLv2 dual-licensed upstream; `contrib/ZSTD4Delphi` bindings carry no license header of their own in this repo |
| [XXHASH4Delphi](https://github.com/YWtheGod/XXHASH4Delphi) | xxHash bindings (used by dedup) | xxHash itself is BSD 2-Clause upstream; `contrib/XXHASH4Delphi` bindings carry no license header of their own in this repo |
| LZO | LZO codec family | External plugin, GPL upstream (LZO itself), not vendored |
| fast-lzma2 | LZMA2 codec | External plugin, not vendored — public domain upstream |
| [srep](https://github.com/Intensity/srep) | external dedup (`-dd<N>`) | External plugin; the Windows threading port added in this repo (`contrib/srep-win32/ThreadsWin32.{h,c}`) is adapted from the LZMA SDK's public-domain Win32 threading code |
| [grittibanzli](https://github.com/mkirchner/grittibanzli) | vendored but **not built** — see [Relationship to xtool](Relationship-to-xtool#project-history) | Apache License 2.0 (`contrib/grittibanzli/LICENSE`) |
| [mORMot](https://github.com/synopse/mORMot) | framework utilities used internally | MPL 1.1 / GPL 2.0 / LGPL 2.1 tri-license (per `contrib/mORMot/SynCommons.pas` header) — you may use it under any one of the three |
| [Delphi_MemoryModule](https://github.com/Fr0sT-Brutal/Delphi_MemoryModule) | in-memory DLL loading | MPL 2.0 (original C code by Joachim Bauch, per header in `contrib/Delphi_MemoryModule/MemoryModule.pas`); the Delphi translation itself is credited to Fr0sT but carries no separate license grant of its own in this repo |
| [ParseExpression](http://www.dataloy.ro or similar, by Egbert van Nes) | expression parser (`-c#`/`-dm#` size expressions) | "Freeware with source" per `contrib/ParseExpression/readme.txt` — not an OSI-approved license, but source is freely distributable per the author's own terms |
| [FastMM4-AVX](https://github.com/maximmasiutin/FastMM4-AVX) | alternative memory manager | Dual GPL / LGPL (`contrib/FastMM4-AVX/license_gpl.txt`, `license_lgpl.txt`) — **but not compiled into the default build**: `ytool.dpr` has `{.$DEFINE UseFastMM}` (the leading `.` disables the define in FPC/Delphi conditional syntax), so this dependency doesn't apply to the binaries in [Releases and Downloads](Releases-and-Downloads) as shipped |

## Why FastMM4-AVX matters here specifically

It's the one vendored component with a copyleft license (GPL/LGPL), which would matter
for anyone redistributing a build with it enabled. Since it's disabled by default and
you'd have to deliberately flip that define yourself, the shipped `ytool` binary has no
GPL/LGPL entanglement.
