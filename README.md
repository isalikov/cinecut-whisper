# cinecut-whisper

Builds of `whisper-cli` from [whisper.cpp](https://github.com/ggml-org/whisper.cpp) for Cinecut Pro: one file per system, linked only to what every system has. The source is not changed; its version and checksum are in [the workflow](.github/workflows/whisper.yml).

| Archive | Needs |
|---|---|
| `aarch64-apple-darwin` | macOS 15, Apple silicon; uses Metal |
| `x86_64-apple-darwin` | macOS 15, Intel with AVX2, FMA and F16C |
| `x86_64-pc-windows-msvc` | Windows 10, a processor with AVX2, FMA and F16C |
| `x86_64-unknown-linux-gnu` | glibc 2.34, a processor with AVX2, FMA and F16C |
| `aarch64-unknown-linux-gnu` | glibc 2.34 |

The archives and `SHA256SUMS` are in the [releases](https://github.com/isalikov/cinecut-whisper/releases). No speech model is included.

A new version: change `VERSION` and `SOURCE_SHA256` in the workflow and run it by hand.

whisper.cpp is under the MIT License, which is in every archive.
