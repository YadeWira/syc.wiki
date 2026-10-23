# sylz format

Format **v2**, **frozen at tag [v0.2.2](https://github.com/YadeWira/syc/tree/v0.2.2)** (commit `24638678e90691faad11ce1cdbcac7fa1ea2f427`); v0.2.0–0.2.1 wrote v1. The token table is `SYLZ_TOKENS` in [`src/sylz.pas` at v0.2.2](https://github.com/YadeWira/syc/blob/v0.2.2/src/sylz.pas).

Frozen means: zpaq-std decodes this format with its own ZPAQL decoder, so any later change to the block format is a new format (v3) under a new codec name, and v2 stays as it is here. One block per call: the caller stores the decoded size (the CLI's container does). Little-endian throughout.

```
block    := ctrlLen:u32  control[ctrlLen]  literals[...]
control  := sequence*
sequence := token  offset:u16  [literal-length-ext]  [match-length-ext]
token    := index into SYLZ_TOKENS (src/sylz.pas):
              0..209    exact (literals, match) pair: literals <= 15, match <= 32
              210..225  literals = token - 210, match = 4 + ext
              226..254  literals = ext,         match = 4 + (token - 226)
              255       literals = ext,         match = 4 + ext
offset   := distance - 1   (distances 1..65536)
ext      := 255-run bytes: each byte adds itself, 255 means another
            byte follows; the literal extension comes first
```

Each sequence takes its literals from the front of the literal stream, then copies its match. Whatever is left in the literal stream after the last sequence is the end of the block. A block with no matches is a header with `ctrlLen = 0` followed by the data.

## Format v3 (experimental)

v2 plus optionally entropy-coded literals. **A v2 block is a valid v3 block**; a v3 block sets bit 31 of the first u32, which a v2-only decoder (zpaq-std's ZPAQSYLZ included) rejects as an impossible control length instead of misreading it.

```
block       := hdr:u32  control[ctrlLen]  litsection
hdr         := ctrlLen | (bit 31: literals entropy-coded)
litsection  := literals[...]                    bit 31 clear (as in v2)
             | litCount:u32  chunk*             bit 31 set
chunk       := 0x00 raw[c]
             | 0x02 lengths[128] size1:u16 size2:u16 size3:u16 size4:u16 stream1..4
             | 0x01 lengths[128] size1:u16 size2:u16 size3:u16 stream1..4   (read only)
```

Chunks cover 65536 literals each (the last one fewer). A Huffman chunk is canonical, codes 1..11 bits; `lengths` packs symbol 2k's length in the low nibble of byte k and 2k+1's in the high nibble (0 = absent), and must form a complete prefix code over at least two symbols. A Huffman chunk must cover at least 256 symbols (smaller chunks are raw; decoders reject modes 1 and 2 below that, where the four-run split degenerates: c = 5 gives runs of 2, 2, 2 and -1). Its c symbols are split into four runs of q = (c + 3) / 4 (the last one shorter), each in its own stream, LSB first (a code's first bit is the lowest unused bit, as in deflate). Mode 2 (syc 0.2.14 on) gives all four stream sizes, so where the next chunk starts is known without decoding this one (chunks can be decoded in parallel), each stream must end inside its size, and the chunk is exactly its header plus the four sizes; it costs 2 bytes per 64 KiB chunk. Mode 1 (written by syc 0.2.4 to 0.2.13, still read) leaves stream 4's size out: it ends where its last code does. The chunks must take the rest of the block exactly. The encoder codes a chunk only when that saves at least 4% of it.

The decoder decodes the chunks into a literal buffer first, then runs the v2 sequence decoder over it.

## Why two streams

In a single interleaved stream (LZ4's layout) the next token sits after the current sequence's literals, so the decoder can't load it before it knows the literal length. With a separate control stream the next token is always 3 bytes on (plus the occasional extension), so consecutive sequences overlap in the CPU. This is the idea misa77's light format is built on.

## Why a token table

v1 split the token into 3 bits of literal length (0..6) and 5 of match length (4..34), with an extension when a field was saturated. Profiled with `perf`, 65% of the decoder's branch misses were on "is this field extended" — 15.5% of level-1 sequences on silesia.tar needed one, and which ones can't be predicted. A branch-free extension was slower: the next token's address then waits on this sequence's loads, while a predicted branch lets the CPU run ahead on ctrl + 3.

So v2 makes extensions rare. The joint distribution of (literals, match) is concentrated, and the 210 most frequent pairs inside the fixed-copy region (literals <= 15, match <= 32, so the decoder copies 16 + 32 bytes with no loop) cover far more sequences than the bit split:

| sequences needing no extension | v1 (3/5 bits) | v2 (table) |
|---|---|---|
| silesia.tar, level 1 | 84.5% | 90.9% |
| silesia.tar, level 9 | 87.7% | 91.8% |
| mixed corpus, level 1 | 79.0% | 87.9% |
| mixed corpus, level 9 | 83.0% | 89.2% |

The mixed corpus is 141 MB of samples of text, documents, executables, fonts, images, audio and more, so the table isn't tuned to Silesia alone; each input weighs the same. `bench/sylztable.pas` derives the table from sample blocks. Wider regions (literals up to 31, match up to 64) stay within a point and need wider copies.

Result: ratio 44.62 -> 44.18% (silesia -1), decode +5% (silesia -1) to +8.6% (mixed -1), compression speed unchanged.

## Other measurements behind the format

From the v1 analysis (`bench/sylzstats`, silesia.tar):

- Offsets under 16 are 1.6–2.3% of matches: they stay allowed, behind a rarely taken branch.
- Repeat offsets are 2.6–4.6%: with a fixed 3-byte control entry they would save nothing. Left for a later format with entropy coding.
- 11–21% of offsets are in the top 32 KiB of the window, so the high levels would gain from a larger window: a later "heavy" format.

## Decoding safely

The decoder never reads or writes out of bounds on corrupt input and returns -1. It runs a fast loop with unchecked wide copies while every stream is at least a margin away from its end (control 3, literals 16, output 64 bytes), and an exact, fully checked loop for the tail and for any sequence that doesn't fit the margins.

## History

- **v2**: token table (this page).
- **v1**: same layout, token split 3/5 bits.
- **v0** was byte-compatible with the LZ4 block format: a calibration step, so the Pascal decoder could be timed against the C one on identical streams (it ran at 72–76% of C). It is in git history before v1.
