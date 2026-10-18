# Benchmarks

## Method

- silesia.tar (211,957,760 bytes), in memory, the whole file as one block.
- One thread, pinned with `taskset -c 9`, Xeon E5-2697A v4 (Broadwell, 2.6 GHz).
- Speeds are the best of repeated runs over at least 2–3 s, MB = 10^6 bytes, on the input size (as lzbench).
- Competitors: lzbench 2.4.1 built with GCC 14.2, on the same core in the same session.
- The machine is shared: runs vary by up to ~10%.

```sh
taskset -c 9 out/sylzbench -l 1,9 -t 3 silesia.tar
SYLZ_NOASM=1 taskset -c 9 out/sylzbench -l 1,9 -t 3 silesia.tar   # Pascal paths only
```

## Fast levels (2026-10-18 11:01, load ~2, one session)

| codec | compress | decompress | ratio |
|---|---|---|---|
| lz4 1.10.0 | 492 MB/s | 2979 MB/s | 47.59% |
| lz4 --fast -4 | 598 MB/s | 3039 MB/s | 51.45% |
| zxc 0.15.0 -2 | 330 MB/s | 3923 MB/s | 53.86% |
| zxc 0.15.0 -3 | 159 MB/s | 3464 MB/s | 46.65% |
| zxc 0.15.0 -4 | 117 MB/s | 3421 MB/s | 43.43% |
| zxc 0.15.0 -5 | 69.8 MB/s | 3454 MB/s | 40.83% |
| misa77 0.6.0 --1 | 277 MB/s | 3979 MB/s | 46.74% |
| misa77 0.6.0 -0 | 171 MB/s | 3963 MB/s | 44.60% |
| **sylz --fast=2** | 565 MB/s | 3364 MB/s | 48.64% |
| **sylz --fast=1** | 508 MB/s | 3433 MB/s | 46.51% |
| **sylz -1** | 432 MB/s | 3421 MB/s | 45.26% |
| **sylz -2** | 322 MB/s | 3245 MB/s | 44.20% |
| sylz -3 | 73.7 MB/s | 3002 MB/s | 40.75% |

The fast levels hash 6 bytes (5 before 2026-10-18) and differ only in the hash table size: 2^12, 2^13, 2^14, 2^16. The sweep behind it is in NOTES.md.

## zxc (2026-10-18, load ~5)

[zxc](https://github.com/hellobertrand/zxc) 0.15.0, same core, lzbench 2.4.1 without `-march=native` (zxc's own published numbers use it):

| codec | compress | decompress | ratio |
|---|---|---|---|
| zxc -1 | 522 MB/s | 3936 MB/s | 61.76% |
| zxc -2 | 364 MB/s | 3894 MB/s | 53.86% |
| zxc -3 | 160 MB/s | 3422 MB/s | 46.65% |
| zxc -4 | 117 MB/s | 3414 MB/s | 43.43% |
| zxc -5 | 71.3 MB/s | 3407 MB/s | 40.83% |
| zxc -6 | 9.42 MB/s | 2755 MB/s | 36.28% |
| zxc -7 | 6.30 MB/s | 1856 MB/s | 33.09% |
| lz4 (same run) | 515 MB/s | 3080 MB/s | 47.59% |
| sylz -1 (same load) | 383 MB/s | 3103 MB/s | 44.18% |
| sylz -2 | 73.4 MB/s | 2892 MB/s | 40.75% |
| sylz -9 | 21.2 MB/s | 3333 MB/s | 36.60% |

zxc leads around 40–46%, sylz around 36%; sylz compresses 3.3x faster at a similar ratio.

## Format v2 (2026-10-17 23:18, load ~1)

| codec | compress | decompress | ratio |
|---|---|---|---|
| lz4 1.10.0 | 544 MB/s | 3302 MB/s | 47.59% |
| misa77 0.6.0 --1 | 284 MB/s | 3995 MB/s | 46.74% |
| misa77 0.6.0 -0 | 171 MB/s | 3962 MB/s | 44.60% |
| misa77 0.6.0 -1 | 51.8 MB/s | 4118 MB/s | 42.64% |
| misa77 0.6.0 -3 | 11.3 MB/s | 3785 MB/s | 37.76% |
| lizard 2.1 -10 | 436 MB/s | 2960 MB/s | 48.78% |
| zstd 1.5.7 --fast=1 | 392 MB/s | 1402 MB/s | 41.01% |
| zstd 1.5.7 -1 | 345 MB/s | 1146 MB/s | 34.53% |
| lz4hc 1.10.0 -9 | 28.2 MB/s | 3230 MB/s | 36.75% |
| **sylz -1** | **423 MB/s** | **3178 MB/s** | **44.18%** |
| sylz -2 | 77.3 MB/s | 3069 MB/s | 40.75% |
| **sylz -9** | 21.9 MB/s | 3229 MB/s | 36.60% |

v1 against v2, same session:

| | v1 decode | v2 decode | v1 ratio | v2 ratio |
|---|---|---|---|---|
| silesia -1 | 3000 MB/s | 3150 MB/s | 44.62% | 44.18% |
| silesia -9 | 3209 MB/s | 3254 MB/s | 36.88% | 36.60% |
| mixed -1 | 3143 MB/s | 3411 MB/s | 65.30% | 64.96% |
| mixed -9 | 3196 MB/s | 3380 MB/s | 61.01% | 60.73% |

## First levels, format v1 (2026-10-17 22:00, load 2-7)


| codec | compress | decompress | ratio |
|---|---|---|---|
| lz4 1.10.0 | 515 MB/s | 3105 MB/s | 47.59% |
| lz4 --fast -4 | 613 MB/s | 3169 MB/s | 51.45% |
| misa77 0.6.0 --1 | 260 MB/s | 3746 MB/s | 46.74% |
| misa77 0.6.0 -0 | 157 MB/s | 3907 MB/s | 44.60% |
| misa77 0.6.0 -1 | 50.4 MB/s | 4101 MB/s | 42.64% |
| lizard 2.1 -10 | 433 MB/s | 2965 MB/s | 48.78% |
| zstd 1.5.7 -1 | 345 MB/s | 1135 MB/s | 34.53% |
| zstd 1.5.7 --fast=1 | 397 MB/s | 1405 MB/s | 41.01% |
| **sylz -1** | **402 MB/s** | **2930 MB/s** | **44.62%** |
| sylz -2 | 76 MB/s | 2930 MB/s | 41.05% |
| **sylz -9** | 22.5 MB/s | 3150 MB/s | 36.88% |

## Higher levels (2026-10-17, sylz v0 at the time)

| codec | compress | decompress | ratio |
|---|---|---|---|
| lz4hc -9 | 27.9 MB/s | 2977 MB/s | 36.75% |
| lz4hc -12 | 8.98 MB/s | 2889 MB/s | 36.45% |
| misa77 -3 | 10.3 MB/s | 3517 MB/s | 37.76% |
| lizard -19 | 3.61 MB/s | 2720 MB/s | 36.52% |

## Assembler vs Pascal (sylz v1)

| | compress | decompress |
|---|---|---|
| level 1, x86-64 assembler | 402 MB/s | 2930 MB/s |
| level 1, Pascal | 262 MB/s | 2303 MB/s |
| level 9, assembler decoder | — | 3150 MB/s |
| level 9, Pascal | — | 2456 MB/s |

## Level 1 hash table size

| entries | compress | ratio |
|---|---|---|
| 2^12 | 281 MB/s | 47.70% |
| 2^13 | 264 MB/s | 45.78% |
| **2^14** (used) | 236 MB/s | 44.69% |
| 2^15 | 207 MB/s | 44.08% |
| 2^16 | 194 MB/s | 43.74% |

(Pascal compressor, before the assembler.) At lz4's table size the ratio matches lz4's.

## How the decoder got here (level 9)

v0: 830 MB/s (pointers on the stack) → 2031 (call-free fast loop) → 2095 (smaller live set). v1: 1834 (lengths passed by `var`) → 2210 (extensions inline) → 2458 (limits in a record) → 3100 (assembler) → 3150 (counted mode). What each step means: [[Free Pascal codegen notes]].
