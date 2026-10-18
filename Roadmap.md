# Roadmap

Rough order; nothing here is a promise.

## sylz

- Decoder: find where the ~15 cycles per sequence go (needs `perf`) and close the gap to misa77 (3907 MB/s at the same ratio).
- Levels 2–4: today level 1 compresses at 402 MB/s and level 2 at 76; there is room for levels in between.
- Optimal parsing for the high levels: better ratio at the same decode speed.
- i386 assembler (32-bit Windows 7 and Linux).
- A "heavy" variant with a larger window for the high levels.

## Beyond sylz

- Codecs further along the curve: LZ + entropy coding (zstd / lz6 class), high ratio (LZMA class).
- The archive format and the real command line, designed from scratch.
- Multi-threading sized for 1–4 cores.
