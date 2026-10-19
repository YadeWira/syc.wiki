# Roadmap

Rough order; nothing here is a promise.

## sylz

- Levels 4–8 (hash chains): level 4 compresses at ~60 MB/s, a third of level 3, and on some files (dickens) to a worse ratio. They insert and search every position and wait on their head table; the two-table design of levels 2–3 points the way.
- Format v3 (`-ec`): decodes at ~2200–2400 MB/s against v2's ~3100–3400, with the Huffman decoder at this CPU's limit (latency bound). Options: decode the literal chunks on a second thread, a higher minimum gain per chunk, or accept it as a slower high-ratio mode. Not frozen until that is settled.
- Entropy-coding tokens and offsets too (order-0 per chunk promised ~30.5% at the top level).
- i386 assembler (32-bit Windows 7 and Linux).
- A "heavy" variant with a larger window for the high levels.

Done: decoder profiled and tuned (format v2's token table, assembler fast loop); fast levels 0–1 (16-bit tables, closed 2026-10-18); levels 2–3 rebuilt on two hash tables (v0.2.6); decode-aware optimal parsing at levels 9–10.

## Beyond sylz

- Codecs further along the curve: LZ + entropy coding (zstd / lz6 class), high ratio (LZMA class).
- The archive format and the real command line, designed from scratch.
- Multi-threading sized for 1–4 cores.
