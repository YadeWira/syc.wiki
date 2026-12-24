# syc

A streaming archiver and compressor with its own LZ codecs, written from scratch in Free Pascal, with C and assembler for the hottest loops. Tuned for modest hardware.

**v1.1.0, stable.** Through 1.x the commands, their options, the exit status, the output scripts read and every format stay as they are ([[Usage]]: what stays the same); frozen formats never change.

## Where things stand

| part | state |
|---|---|
| **sylz** fast LZ codec | format v2 (frozen at v0.2.2) and v3 (`-ec`, Huffman-coded literals; frozen at v0.2.14), levels 0–10, safe decoder, x86-64 assembler and C beside a Pascal reference; the same bytes on every target. Formats v4 and v5 (`--format 4`; frozen at v0.8.0): smaller and faster to compress and to decompress than v2 and v3 at every level, on x86-64 and arm64 |
| zpaq-std plugin | one file, four codecs: sylz (v2), sylzec (v3), sylz4 (v4) and sylz5 (v5); Linux x86-64/arm64, Windows x86-64/32-bit |
| command line | archives (`a`, `x`, `l`, `i`, `t`: versions, deduplication, metadata) and single-file streams (`c`, `d`); a benchmark (`b`), a self-test (`s`) and a report for bug reports (`r`); see [[Usage]] |
| archive and stream formats | `.syc` format 2 and `.sylz` version 4, frozen at v0.4.0; encrypted `.syc` format 4 and `.sylz` version 6, frozen at v0.10.0 (format 3 and version 5 of v0.5.0–0.9.x still read); see [[syc encryption]] |
| platforms | Linux x86-64/arm64/x86, Windows x86-64/x86; CI tests all of them on every push and checks they write the same bytes ([[Building]]). macOS arm64: theoretical support, untested |
| Rust syc v0.1.x | frozen in [`legacy/rust/`](https://github.com/YadeWira/syc/tree/master/legacy/rust), see [[Legacy Rust syc]] |

## Pages

- [[sylz format]] — the block format, and why it is shaped that way
- [[Benchmarks]] — numbers against lz4, lz4hc, misa77, lizard, zxc, zstd, and how they are taken
- [[Memory and speed]] — what each level costs on one core: speed and peak memory, 64- and 32-bit, Windows, arm64; threads and block size
- [[Building]] — Free Pascal build, every platform, cross-compiling, tests, CI
- [[zpaq-std plugin]] — sylz as `-ma:sylz` and `-ma:sylzec` in zpaq-std
- [[Free Pascal codegen notes]] — what makes FPC code fast or slow, measured
- [[Versioning and releases]]
- [[Roadmap]]
- [[Legacy Rust syc]]

## Competitors

misa77, lz5-ex, lizard, zxc (fast LZ); zstd, lz6 (LZ + entropy coding); ultra-fast-lzma2 (high ratio).
