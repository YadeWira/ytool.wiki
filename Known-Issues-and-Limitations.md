# Known Issues and Limitations

Single consolidated list — other pages link here rather than restating these caveats
inconsistently.

## Unavailable codecs

| Codec | Status | Why |
|---|---|---|
| Oodle | 🔒 Dormant | Proprietary. Loader is open and ready (`-oodle<path>`, the `-oodl#` multi-library attempt); activates only if *you* supply your own `oo2core`/`oo2ext` library. No open-source encoder exists that reliably round-trips arbitrary real-world Oodle streams, so a self-contained open build is not possible. |
| TAK | ❌ Impossible | No open-source **encoder** exists anywhere, only a reverse-engineered decoder (FFmpeg). `decode(precomp(x))==x` requires re-encoding to verify — with nothing to re-encode with, there's no path forward at all, not even a dormant/loader-ready one. |
| `jojpeg` | ❌ Unavailable | No known public source for the library this codec would load. Unlike Oodle, there's no confirmed legal path for a user to supply one either. |

See [Codec Reference](Codec-Reference#closed--unavailable-codecs) for detail.

## Legacy toolkit reliability

| Command | Status |
|---|---|
| `find` → `extract` | ✅ Verified bit-exact end-to-end |
| `erase` | ⚠️ Finds matches correctly; the actual erase effect wasn't independently verified |
| `generate` | ⚠️ Runs, produces output in a format whose real consumer was never conclusively identified |
| `replace` | ❌ **Inconsistent exit codes** (`0` vs `2`, no error message) across identical repeated runs — likely latent concurrency bug, not investigated further |

Full detail: [Legacy Toolkit](Legacy-Toolkit).

## Documentation/metadata inconsistency

`LICENSE` states `Copyright (c) 2016-2022 Razor12911`; the MIT header embedded at the
top of `ytool.dpr` states `2016-2023`. Noted here factually — not fixed, not urgent,
just worth knowing both exist if you're checking copyright years programmatically.

## No CI

There is no automated CI running `tests/regression.sh` on this repo — see
[Contributing](Contributing). Every verification claim in this wiki (codec round-trips,
the [Testing & Regression Suite](Testing-and-Regression-Suite) pass counts) was run
manually, not by a bot on every commit.

## No performance/benchmark data

No compression-ratio or speed benchmarks have been published for `ytool` — none exist
to publish yet. Not claimed anywhere in this wiki; if you run your own, consider
opening an issue with the numbers.
