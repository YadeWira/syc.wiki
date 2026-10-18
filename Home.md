# syc

A streaming archiver and compressor with its own LZ codecs, written from scratch in Free Pascal. Tuned for modest hardware.

**v0.2.x, pre-release.** Every release stays a pre-release until v1.0.0; formats can change between versions.

## Where things stand

| part | state |
|---|---|
| **sylz** fast LZ codec | format v2 (frozen at v0.2.2), levels 1–12, safe decoder, x86-64 assembler for the decoder and level 1 |
| zpaq-std plugin | `-ma:sylz`, Linux x86-64/arm64, Windows x86-64/32-bit |
| command line | minimal placeholder (`syc c` / `syc d`); the real CLI will be designed from scratch |
| archive format | not started; the CLI's single-file container is provisional |
| Rust syc v0.1.x | frozen in [`legacy/rust/`](https://github.com/YadeWira/syc/tree/master/legacy/rust), see [[Legacy Rust syc]] |

## Pages

- [[sylz format]] — the block format, and why it is shaped that way
- [[Benchmarks]] — numbers against lz4, misa77, lizard, zstd, and how they are taken
- [[Building]] — Free Pascal build, cross-compiling, tests
- [[zpaq-std plugin]] — sylz as `-ma:sylz` in zpaq-std
- [[Free Pascal codegen notes]] — what makes FPC code fast or slow, measured
- [[Versioning and releases]]
- [[Roadmap]]
- [[Legacy Rust syc]]

## Competitors

misa77, lz5-ex, lizard, zxc (fast LZ); zstd, lz6 (LZ + entropy coding); ultra-fast-lzma2 (high ratio).
