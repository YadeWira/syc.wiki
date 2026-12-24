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

## Format v3 (frozen at v0.2.14)

v2 plus entropy-coded literals. **A v2 block is a valid v3 block**; a v3 block sets bit 31 of the first u32, which a v2-only decoder (zpaq-std's ZPAQSYLZ included) rejects as an impossible control length instead of misreading it. syc writes it with `-ec`. All integers little-endian.

```
block       := hdr:u32  control[ctrlLen]  litsection
hdr         := ctrlLen (bits 0-30) | bit 31: literals entropy-coded
litsection  := literals[...]                    bit 31 clear: as in v2
             | litCount:u32  chunk*             bit 31 set
chunk       := 0x00  raw[c]
             | 0x02  lengths[128]  size1:u16 size2:u16 size3:u16 size4:u16  stream1 stream2 stream3 stream4
             | 0x01  lengths[128]  size1:u16 size2:u16 size3:u16  stream1 stream2 stream3 stream4
                     (mode 1: written by syc 0.2.4-0.2.13; read, never written)
```

**The control stream** is v2's, unchanged: the same tokens, offsets and extensions. Only where the literals come from differs.

**The literal section** (bit 31 set): `litCount` (1 .. the block's decoded size) literals, in chunks of 65536 each, the last one `c = litCount - 65536k` (1 .. 65536). The chunks must use the rest of the block exactly. Decoding: the chunks into a literal buffer of `litCount` bytes, then v2's sequence decoder over the control stream and that buffer (its tail literals included), so it must consume exactly `litCount` literals.

**A raw chunk** (`0x00`) is its `c` bytes.

**A Huffman chunk** (`0x02`, or `0x01`) needs `c >= 256` (decoders reject smaller ones: the four-run split degenerates, c = 5 gives runs of 2, 2, 2 and -1):

- `lengths`: symbol 2k's code length in the low nibble of byte k, 2k+1's in the high nibble; 0 = the symbol does not occur, else 1 .. 11. The lengths must form a **complete** prefix code (Σ 2^(11 - len) = 2^11) over **at least two** symbols; anything else is rejected.
- **Canonical codes**, as deflate's: `next[1] = 0`, `next[b + 1] = (next[b] + count[b]) << 1` for b = 1 .. 11; then symbols in increasing order each take `code = next[len]++`. A code is written **LSB first**: its bits reversed (code bit len-1 first), so that the first bit of a code is the lowest unused bit of the stream.
- **Four streams**: the chunk's `c` symbols split into runs of `q = (c + 3) div 4` (stream 1: symbols 0 .. q-1, stream 2: q .. 2q-1, stream 3: 2q .. 3q-1, stream 4 the remaining `c - 3q`, possibly fewer than q). Each run is coded into its own stream: bits fill each byte from bit 0 up, the last byte padded with zero bits; the next stream starts at the next byte.
- **Sizes** (mode 2): `size1 .. size4` are the streams' byte lengths; the chunk is exactly `1 + 128 + 8 + size1 + .. + size4` bytes, and each stream must end inside its own bytes (a decoder may read zeros past a stream's end, but if its codes end past the stream's size the chunk is rejected). Mode 1 has no `size4`: stream 4 ends where its last code does (rounded up to a byte), which is where the next chunk starts.
- The encoder Huffman-codes a chunk only when that saves at least 4% of it (else raw).

A decoder (what `HufDecodeChunk` in `src/sylzhuf.pas` does): build a 2^11-entry table, entry `i` = (symbol, length) of the code whose reversed bits are the low `len` bits of `i`; then for each stream keep a little-endian bit buffer, and per symbol take `t[buf & 2047]`, output its symbol, drop its length from the buffer.

**Limits, for a decoder**:

- code lengths 1 .. 11 (`MAXBITS` = 11); a 4-bit length of 12 .. 15 is malformed;
- `size1 .. size4`: u16 little-endian, so a stream is at most 65535 bytes (a chunk of 65536 literals at 11 bits needs 22528 per stream);
- `litCount` u32, at most the block's decoded size; chunks of 65536 literals, the last 1 .. 65536;
- the encoder writes mode 2 (never mode 1) and raw chunks; a v3 block whose chunks would not be smaller than the v2 literal stream is written as v2 instead, so **a sylzec block may be a plain v2 block**: a decoder for it must read both.

**Damaged data**: a decoder must reject, never loop and never read or write outside the block and the decoded size. Every loop above is bounded by a count known before it starts (sequences by the control stream's length, extensions by the bytes left in it, symbols by the run length, chunks by `litCount`), so a decoder written this way always ends. Reject: an unknown chunk mode; a Huffman chunk under 256 symbols; lengths over 11, or not a complete code over two or more symbols; a stream whose codes end past its size; sizes past the block; chunks that do not end exactly at the block's end; then everything v2 rejects (sequences past the control stream, literal runs past the literals, matches before the output's start or past its end, tail literals that do not fill the block exactly).

**Reference**: `tools/sylz_ref.py` in the repository decodes v2 and v3 blocks straight from this description (an oracle for other decoders; it raises on anything above), and `tests/sylzvectors.pas` writes test vectors (each case's original and what compress() returns at levels 0 .. 10, in both formats); the release carries them as `sylz-vectors.zip`.

**Stability**: frozen at tag v0.2.14. From then on any change is a new format (a new codec name in zpaq-std). Mode 1 stays readable.

## Formats v4 and v5 (frozen at v0.8.0)

**Frozen at tag v0.8.0** (the layout syc 0.7.0 wrote; syc 0.6.0 wrote an earlier, different layout, which is not read). From then on any change is a new format, and these stay as described here. syc writes them with `--format 4` (v4) and `--format 4 -ec` or `--format 5` (v5); in `.syc` archives and `.sylz` streams they are codec 2; zpaq-std's plugin codecs `sylz4` and `sylz5`. v5 is to v4 what v3 is to v2: the same block with the literals in Huffman chunks (with eight streams).

What changes from v2, and why:

- **Three streams**: tokens, offsets, literals. A token is one byte, so the decoder finds the next one whatever the sequence holds, and a sequence only takes two offset bytes when it needs them.
- **The previous offset again** ("repeat offset"): a token can say "the same distance as the last match", which costs no offset bytes. In structured data (records, tables, executables) a fifth to a half of the matches are of this kind; such a match may be as short as 2 bytes.
- **Split sequences instead of escapes**: a token with no match (literals only) and a token with no literals at the previous offset let the encoder write a 20-literal run or a 50-byte match as two plain tokens, which the decoder's fast loop takes without a branch. Only literal runs over 32 and matches over 64 need an extension (the encoder's choice; the format allows either way).
- **A token table that each chunk can change**: a block starts with the built-in table, and a chunk can replace entries of it, 3 bytes each, with the pairs its sequences use more; the chunks after it go on from that table.
- **Small headers**: a block of one small chunk has that chunk's header and the offsets' count in its own 4-byte header, and the offsets' count is otherwise 1 to 5 bytes, so a 4 KiB block pays no more header than in v2.
- **Eight Huffman streams** in v5's literal chunks, so that a decoder is not bound by one stream's chain from symbol to symbol.

Where it stands (syc 0.7.0, 2026-11-13; arm64 measured on GitHub's machines for 0.8.0, see [[Benchmarks]]; one block of each corpus, one core, user-space cycles from `perf stat`; tables: [[Benchmarks]] and the README): at every level 0-10 v4 is smaller than v2 and v5 smaller than v3, on silesia.tar, on the mixed corpus and on every file of Silesia; v4 decodes in 11-26% fewer cycles than v2 on silesia.tar (5-14% on the mixed corpus), v5 in 18-28% fewer than v3 (21-27%); and both compress in fewer: v4 5-18% fewer than v2 on silesia.tar (8-39% on the mixed corpus), v5 5-36% fewer than v3 (7-38%). In syc 0.6.0 (an earlier layout, which 0.7.0 does not read) v4 compressed 11-19% slower than v2 at levels 0-3 and v5 decoded up to 14% slower than v3.

syc's encoder (an encoder's choices, not the format's): at levels 0-3 a chunk's first 8192 sequences are recorded, the table's update made from them, and the rest of the chunk's tokens written as the sequences are found, up to 131072 token bytes; at levels 4-10 each chunk's update comes from all of its 131072 sequences. A block that would come out bigger than its input is written with no tokens.

All integers little-endian.

```
block     := hdr:u32  tokens[tokLen]  [offCount]  offsets[2 * offCount]  litsection
hdr       := bit 31: literals entropy-coded (v5) | bit 30: always set | bit 29: 0
             | tokLen (bits 0-28)
           | bit 31 | bit 30 | bit 29: 1, one chunk
             | bit 28: that chunk's update flag | offCount (bits 14-27) | tokLen (bits 0-13)
offCount  := 1 to 5 bytes, 7 bits each, low bits first, bit 7 set on all but the last;
             only with bit 29 clear and tokLen > 0
tokens    := chunk*                          exactly tokLen bytes
chunk     := chdr  [update]  token-bytes[n]  bit 29 set: one chunk, no chdr, n = tokLen
chdr      := u16: bit 0: an update follows | bit 1: 0 | n (bits 2-15)
           | u32: bit 0: an update follows | bit 1: 1 | n (bits 2-31)
update    := (count - 1):u8  (code:u8  entry:u16) * count
offsets   := (distance - 1):u16 *
litsection:= literals[...]                   bit 31 clear
           | litCount:u32  chunk5*           bit 31 set: as in format v3, with chunk5
chunk5    := 0x00  raw[c]
           | 0x03  lengths[128]  size1:u16 .. size8:u16  stream1 .. stream8
```

Bit 30 of the first u32 tells a v4/v5 block from a v2/v3 one (whose decoders reject it as an impossible control length). A block without tokens (all literals) has neither an offset count nor offsets.

**An encoder may write a v2 or v3 block instead** where that layout is smaller: syc's does for a block of one chunk with few matches at the previous offset (small inputs, a 4 KiB piece of text say), where this layout's missing codes cost more than its repeats save. A decoder takes each block by its header, so a v4 or v5 stream may hold blocks of the format below it. **A block with no tokens** (`tokLen` 0: the header, then the literals as the tail; in v5 possibly in literal chunks) is valid too; syc writes one where a block would come out bigger than its input.

**A token** is an index into the chunk's table. A table entry gives: the literal length (0..16, or *extended*), the match length (0..32, or *extended*), and whether the match is at a **new offset** (the next two bytes of the offset stream, distance 1..65536) or at the **previous offset** (the distance of the last sequence before it, whatever its match length; 1 at the start of the block).

Decoding a token: its literal length, plus a 255-run extension read from the token bytes if extended (each byte adds itself, 255 means another follows), from the base 0; then its match length, plus an extension if extended, from the base 4 (new offset) or 2 (previous offset); the literal extension comes first. Then: copy the literals from the front of the literal stream; take the offset; copy the match (it may overlap itself). The distance must not reach before the start of the output, also when the match length is 0. A token's extensions lie inside its chunk.

After the last chunk, what is left of the literal stream is the block's tail, and the offset stream must have been used up exactly.

**The table** is the built-in one at the start of every block. A chunk with an update replaces the entries it lists (`code`: the token, `entry`: its new value, as below), for that chunk and the ones after it, until the block ends. An entry is 16 bits:

```
entry := literals (bits 0-4: 0..16, or 31 = extended)
       | match length (bits 5-10: 0..32, or 63 = extended)
       | bit 11: previous offset
       | bits 12-15: 0
```

Any other value is malformed. The built-in table is `SYLZ_TOKENS4` in `src/sylz.pas` (below). An encoder may change any entry; syc's keeps the ones its splitting falls back on (literal-only tokens at the previous offset, 1..16 and extended; every match length with no literals; extended literals with a new offset's 4-byte match) and, for each chunk, gives the codes its sequences ask for least to the pairs they ask for most, while each replacement saves more token bytes than its 3 (`UpdateTable4`). At levels 0-3 the update is made from the chunk's first 8192 sequences, each counted as 16 and with no more replacements than those sequences leave room for, and the rest of the chunk is written as it is found (a chunk that ends within those 8192, at the block's end, is counted as it is, as at levels 4-10); at levels 4-10 from all of the chunk's sequences.

**The built-in table** (code: literals, match, offset), generated by `tools/sylz4_table.py` from blocks of Silesia and the mixed corpus at every level:

```
  0 (0,4,new)    1 (0,5,new)    2 (0,6,new)    3 (0,7,new)    4 (0,8,new)    5 (0,9,new)
  6 (0,10,new)    7 (0,11,new)    8 (0,12,new)    9 (0,13,new)   10 (0,14,new)   11 (0,15,new)
 12 (0,16,new)   13 (0,17,new)   14 (0,18,new)   15 (0,19,new)   16 (0,20,new)   17 (0,21,new)
 18 (0,22,new)   19 (0,23,new)   20 (0,24,new)   21 (0,25,new)   22 (0,26,new)   23 (0,27,new)
 24 (0,28,new)   25 (0,29,new)   26 (0,30,new)   27 (0,31,new)   28 (0,32,new)   29 (1,4,new)
 30 (1,5,new)   31 (1,6,new)   32 (1,7,new)   33 (1,8,new)   34 (1,9,new)   35 (1,10,new)
 36 (1,11,new)   37 (1,12,new)   38 (1,13,new)   39 (1,14,new)   40 (1,15,new)   41 (1,16,new)
 42 (1,17,new)   43 (1,18,new)   44 (1,19,new)   45 (1,20,new)   46 (1,21,new)   47 (1,23,new)
 48 (1,27,new)   49 (1,30,new)   50 (1,31,new)   51 (1,32,new)   52 (2,4,new)   53 (2,5,new)
 54 (2,6,new)   55 (2,7,new)   56 (2,8,new)   57 (2,9,new)   58 (2,10,new)   59 (2,11,new)
 60 (2,12,new)   61 (2,13,new)   62 (2,14,new)   63 (2,15,new)   64 (2,16,new)   65 (2,18,new)
 66 (2,21,new)   67 (2,30,new)   68 (2,32,new)   69 (3,4,new)   70 (3,5,new)   71 (3,6,new)
 72 (3,7,new)   73 (3,8,new)   74 (3,9,new)   75 (3,10,new)   76 (3,11,new)   77 (3,12,new)
 78 (3,13,new)   79 (3,14,new)   80 (3,32,new)   81 (4,4,new)   82 (4,5,new)   83 (4,6,new)
 84 (4,7,new)   85 (4,8,new)   86 (4,9,new)   87 (4,10,new)   88 (4,11,new)   89 (4,12,new)
 90 (4,32,new)   91 (5,4,new)   92 (5,5,new)   93 (5,6,new)   94 (5,7,new)   95 (5,8,new)
 96 (5,9,new)   97 (5,10,new)   98 (5,11,new)   99 (5,13,new)  100 (6,4,new)  101 (6,5,new)
102 (6,6,new)  103 (6,7,new)  104 (6,8,new)  105 (6,9,new)  106 (6,10,new)  107 (6,12,new)
108 (7,4,new)  109 (7,5,new)  110 (7,6,new)  111 (7,7,new)  112 (7,8,new)  113 (7,9,new)
114 (8,4,new)  115 (8,5,new)  116 (8,6,new)  117 (8,7,new)  118 (8,8,new)  119 (9,4,new)
120 (9,5,new)  121 (9,6,new)  122 (9,7,new)  123 (9,8,new)  124 (10,4,new)  125 (10,5,new)
126 (10,6,new)  127 (10,7,new)  128 (10,8,new)  129 (11,4,new)  130 (11,5,new)  131 (11,6,new)
132 (11,7,new)  133 (11,20,new)  134 (12,4,new)  135 (12,6,new)  136 (12,7,new)  137 (12,20,new)
138 (13,4,new)  139 (13,5,new)  140 (13,6,new)  141 (13,7,new)  142 (14,4,new)  143 (14,6,new)
144 (15,4,new)  145 (15,5,new)  146 (15,6,new)  147 (15,7,new)  148 (15,8,new)  149 (16,4,new)
150 (16,6,new)  151 (0,2,prev)  152 (0,3,prev)  153 (0,4,prev)  154 (0,5,prev)  155 (0,6,prev)
156 (0,7,prev)  157 (0,8,prev)  158 (0,9,prev)  159 (0,10,prev)  160 (0,11,prev)  161 (0,12,prev)
162 (0,13,prev)  163 (0,14,prev)  164 (0,15,prev)  165 (0,16,prev)  166 (0,17,prev)  167 (0,18,prev)
168 (0,19,prev)  169 (0,20,prev)  170 (0,21,prev)  171 (0,22,prev)  172 (0,23,prev)  173 (0,24,prev)
174 (0,25,prev)  175 (0,26,prev)  176 (0,27,prev)  177 (0,28,prev)  178 (0,29,prev)  179 (0,30,prev)
180 (0,31,prev)  181 (0,32,prev)  182 (1,0,prev)  183 (1,4,prev)  184 (1,5,prev)  185 (1,6,prev)
186 (1,7,prev)  187 (1,8,prev)  188 (1,9,prev)  189 (1,10,prev)  190 (1,11,prev)  191 (1,12,prev)
192 (1,13,prev)  193 (1,14,prev)  194 (1,15,prev)  195 (1,16,prev)  196 (1,17,prev)  197 (1,19,prev)
198 (1,20,prev)  199 (1,21,prev)  200 (1,23,prev)  201 (1,27,prev)  202 (1,32,prev)  203 (2,0,prev)
204 (2,4,prev)  205 (2,5,prev)  206 (2,6,prev)  207 (2,7,prev)  208 (2,8,prev)  209 (2,10,prev)
210 (2,14,prev)  211 (2,18,prev)  212 (2,22,prev)  213 (2,30,prev)  214 (2,32,prev)  215 (3,0,prev)
216 (3,4,prev)  217 (3,5,prev)  218 (3,9,prev)  219 (3,13,prev)  220 (4,0,prev)  221 (4,4,prev)
222 (4,5,prev)  223 (5,0,prev)  224 (5,4,prev)  225 (5,6,prev)  226 (5,7,prev)  227 (5,11,prev)
228 (6,0,prev)  229 (6,4,prev)  230 (6,6,prev)  231 (6,10,prev)  232 (7,0,prev)  233 (7,4,prev)
234 (7,5,prev)  235 (7,6,prev)  236 (8,0,prev)  237 (9,0,prev)  238 (10,0,prev)  239 (11,0,prev)
240 (11,5,prev)  241 (12,0,prev)  242 (12,4,prev)  243 (13,0,prev)  244 (14,0,prev)  245 (15,0,prev)
246 (16,0,prev)  247 (ext,5,new)  248 (ext,6,new)  249 (ext,7,new)  250 (ext,8,new)  251 (ext,9,new)
252 (ext,0,prev)  253 (ext,4,new)  254 (0,ext,new)  255 (0,ext,prev)
```

**The literal chunks of v5** are v3's (65536 literals each, the last one 1..65536; the lengths, the canonical codes and the bit order as in v3), except that a Huffman chunk has **eight streams** and deals its `c` symbols out to them in turn: symbol `j` (0-based) is in stream `j mod 8`, which therefore holds `ceil((c - k) / 8)` symbols for stream `k` = 0..7, in order. Its mode byte is `0x03`; modes 1 and 2 are not allowed in v5 (and mode 3 not in v3). `size1 .. size8` are the streams' byte lengths, the chunk is exactly `1 + 128 + 16 + size1 + .. + size8` bytes, each stream must end inside its own bytes, and `c >= 256`, as in v3. Why eight: a decoder's chain from one symbol of a stream to the next (a table load, a shift) takes about 7 cycles, so with four streams it cannot go below 1.75 cycles a literal; with eight a prototype took 1.39 against 1.93 (Silesia's literals), syc's v5 decoder 6-8% fewer cycles per byte at -ec 0 and 1, and dealing the symbols out in turn lets a decoder write each round of eight symbols to consecutive bytes. (syc's v5 parses at v3's levels with v4's parsers.)

**Telling the formats apart.** Every sylz block starts with a u32 whose top two bits say its format, so a decoder for v4 or v5 can take a block of the formats below too (an encoder of v4 may write a v2 block where that is smaller, one of v5 a v2, v3 or v4 block):

| bit 31 | bit 30 | format | where described |
|---|---|---|---|
| 0 | 0 | v2 | above |
| 1 | 0 | v3 | above (its literal chunks of modes 0, 1, 2) |
| 0 | 1 | v4 | this section |
| 1 | 1 | v5 | this section (literal chunks of modes 0, 3) |

zpaq-std's plugin codecs read: `sylz` v2; `sylzec` v2 and v3; `sylz4` v2 and v4; `sylz5` all four. A block of 0 bytes decoded is the 4-byte header and nothing else: `00 00 00 00` from a v2 or v3 encoder, `00 00 00 40` (v4, no tokens) from syc's v4 and v5 encoders. A block that does not compress is written with no tokens (`tokLen` 0, the input as the literals, v4) or, by the container, stored; it is never bigger than `SylzBound(n)` = n + n div 255 + 24 bytes.

**Limits, all of them, for a decoder:**

| what | limit |
|---|---|
| decoded size of a block | at most 2^29 bytes (512 MiB); encoders do not write larger v4/v5 blocks, and a decoder may reject them |
| the block, compressed | at most `SylzBound(n)` (n + n div 255 + 24) |
| `tokLen` | under 2^29; under 2^14 in a block of one chunk (bit 29) |
| `offCount` | under 2^32 (the varint's 5th byte at most 15); under 2^14 in a block of one chunk; and never more than the bytes after it allow (2 each) |
| a chunk's `n` | under 2^14 (2-byte header) or 2^30 (4-byte header); the token bytes of the block bound it anyway. syc writes chunks of at most 131072 token bytes, but a decoder must not assume it |
| chunks per block | no limit of their own: each takes at least 2 bytes of `tokLen` (a chunk of 0 token bytes is valid) |
| an update | 1 to 256 entries (its count byte + 1); an entry may be listed twice (the later one wins) |
| the token table | 256 entries of 16 bits; a decoder keeps the running table (and whatever it derives from it) |
| a token | literals 0..16, or extended; match 0..32, or extended |
| an extended length | a 255-run inside the token's chunk; with the decoded size at most 2^29, every valid length is under 2^29, so a decoder may reject an extension sum of 2^30 or more (syc's 32-bit builds do) |
| distance | 1..65536 (a new offset: the u16 + 1); the previous offset starts at 1 in each block |
| literal chunks (v5) | 65536 literals each, the last 1..65536; mode 3 needs at least 256 (fewer: a raw chunk, mode 0) |
| Huffman codes (v5) | lengths 1..11, a complete prefix code over 2 or more symbols, at most 256 symbols |
| a Huffman stream (v5) | at most 65535 bytes (u16 size); a chunk of 65536 literals at 11 bits needs 11264 per stream |

**Memory a decoder needs**, besides the compressed block (read from front to back, except that the offsets and the literal section start where the token stream ends, so it reads three places at once) and the output (written front to back; a match reads up to 65536 bytes back): the running token table, 256 entries (syc keeps 256 u32 plus a fast copy). v5 adds the literal chunks' decoding: a decoder can decode all literals first, into a buffer of `litCount` bytes (at most the decoded size), as format v3's reference does, or one chunk at a time as the sequences reach them, 65536 bytes (syc's way); each Huffman chunk needs its decode table (2^11 entries of a symbol and a length, as v3).

**The eight streams of a mode-3 chunk, exactly.** `c` symbols, `c >= 256`; stream k (k = 0..7) holds the symbols j with j mod 8 = k, in increasing j, so ceil((c - k) / 8) of them (c >= 256, so every stream has at least 32). The streams are stored one after the other, stream 0 first (`size1` is stream 0's length). Within a stream, as in v3: codes LSB first, a code's first bit the lowest unused bit, each stream starting on a byte, the last byte padded with zeros, and its codes must end inside its `size` bytes. Decoding: symbol 0 from stream 0, symbol 1 from stream 1, ..., symbol 7 from stream 7, symbol 8 from stream 0 again, and so on; or each stream on its own into positions k, k + 8, k + 16, ... (the same result).

**The table's updates, step by step.** At the start of the block, `table := SYLZ_TOKENS4` (the 256 entries listed below). Then for each chunk, in order: if its update flag is set (bit 0 of its header, or bit 28 of the block header in a block of one chunk), read `count - 1` (a byte), then `count` triples (`code`, `entry` u16); for each, in order, `table[code] := entry`, rejecting a malformed entry. Then decode the chunk's token bytes with `table` as it now is. The table is not reset between chunks, only at the next block. Example: a block of two chunks. The first chunk's header `0x0005` is 2 bytes: n = 1 token byte (bits 2-15: 1), bit 0 set: an update follows, `00 07 84 00`: count 1, code 7 becomes entry `0x0084` (4 literals, match 4, new offset), then the token byte `07`: 4 literals and a 4-byte match at a new offset (the built-in code 7 was (0, 11, new)). The second chunk's header `0x0004`: n = 1, no update; its token byte `07` is still (4, 4, new), the first chunk's update in force; and a later block starts again from the built-in table, where code 7 is (0, 11, new). As bytes, with 2 offsets (distance 4 each) and the literals `abcdefgh`: `0A 00 00 40  05 00 00 07 84 00 07  04 00 07  02  03 00 03 00  61 62 63 64 65 66 67 68`, which decodes to the 16 bytes `abcdabcdefghefgh`.

**Fine points**, each covered by a case of `tools/sylz_cases.py` (below):

- **What the container gives.** Neither the decoded size nor the compressed length is in the block: the container stores both (syc's `.sylz` streams and `.syc` archives, zpaq-std's segments). In v4 the literal stream ends where the block ends; in v5 the literal chunks must end exactly there.
- **Table entries with short matches.** Every entry whose fields are in range is valid, whatever its match length: 0..32 at a new offset or at the previous one. A token whose entry says *new offset* always takes the next 2 offset bytes, and that distance becomes the previous offset, also when its match length is 0 (then nothing is copied, but the distance must still not reach before the output's start). Matches of 1, 2 or 3 bytes are copied like any other. An extended match counts from 4 at a new offset and from 2 at the previous one, whatever the entry's match field (it is 63).
- **Extensions.** An extended literal length is the sum of its 255-run bytes from 0 (so a run of 17..30 literals is either an extended length or a literal-only token and another token: an encoder's choice); one byte 0 is a valid extension (no literals). When both lengths of a token are extended, the literal extension comes first.
- **A block of one chunk with no tokens** (bit 29, `tokLen` 0) is valid only with `offCount` 0 and bit 28 clear (an update flag with no bytes to hold the update is rejected). syc never writes one: its block with no tokens is `00 00 00 40` plus the literals.
- **The empty block** is `00 00 00 40` (v4) or `00 00 00 00` (v2): a v5 block always has a literal section, whose count is at least 1, so `C0 00 00 00` is rejected; an encoder of v5 writes a block without literals as v4.
- **A chunk of 0 token bytes** is valid, with or without an update; its update applies to the chunks after it.
- **An update may list a code more than once**; the entries apply in order, so the last one wins.
- **Huffman streams (v5, as v3):** padding bits after a stream's last code are ignored (syc's encoder writes zeros), and a stream may have bytes after its last code: its size counts them and they are skipped. What is checked is that the codes end inside the stream's bytes.
- **The block's size**: syc's encoders never write more than `SylzBound(n)` bytes; a decoder need not check it (`syc d --raw` does, as a sanity check on what it is given).

**Cases** (`tools/sylz_cases.py DIR` writes them, with `DIR/MANIFEST.txt` saying what each covers and its decoded size): 27 good blocks, each covering one rule (among them a 4-byte chunk header, a block of one chunk, a block of one chunk with an update (v4 and v5), a chunk of 0 bytes with an update, a code updated twice, an update of 256 entries, both extensions in one token, a 255-run, an extension byte 0, a 2-byte offset count, an overlapping match, the previous offset at the start, a new offset with a match of 0, matches of 1-3 bytes, v4 and v5 blocks with no tokens, the empty block, v5 literal chunks of modes 3 and 0 and a last chunk under 256, padding and slack in Huffman streams, v2 and v3 blocks as sylz4 and sylz5 may write, the worked example above), and 34 bad ones, each a good block with one change. syc decodes every good one to the bytes `tools/sylz_ref.py` gives and rejects every bad one on its assembler, C and Pascal paths; CI checks it on every platform. Blocks written by syc's encoders at every level: `tests/sylzvectors.pas` (directories `sylz4` and `sylz5`).

**What a decoder must reject** (the bad cases of `tools/sylz_cases.py`):

- the block: `tokLen` past the block; an offset count of more than 5 bytes, over 32 bits, or larger than the bytes after it allow; offsets past the block; a block of one chunk with the update flag and no token bytes; a v5 block too short for its literal count;
- the chunks: a chunk header cut by the end of the token stream; a chunk's `n` past the token stream; an update longer than what is left; a malformed table entry (bits 12-15 set, literals 17..30, match 33..62);
- the tokens: an extension that runs past its chunk; a new-offset token when the offsets are used up; a literal run longer than the literals left or the output; a match (also of 0 bytes) whose distance reaches before the output's start, including the previous offset of 1 at the very start; a match past the decoded size;
- the end: offsets left over; tail literals that do not fill the decoded size exactly, or go past it;
- v5's literal section: a literal count of 0 or over the decoded size; a chunk of a mode other than 0 and 3; a mode-3 chunk under 256 symbols; code lengths over 11, or not a complete prefix code over two or more symbols; a stream whose codes end past its size; stream sizes past the block; bytes left after the literal chunks;
- and in v3, a mode-3 chunk.

A decoder must never read outside the block or write outside the decoded size, on any input, and every loop is bounded by a count known before it starts (tokens by `tokLen`, extensions by their chunk's bytes, symbols by `c`, chunks by `litCount`, update entries by their count), so a decoder written this way always ends.

**The same bytes everywhere**: syc's encoders (x86-64 assembler, C, Pascal; on Linux x86-64, arm64 and x86, Windows x64 and x86; macOS arm64 too when last tested, v1.0.1) write byte-identical v4 and v5 blocks at every level; CI checks it on every push.

**Reference**: `tools/sylz_ref.py` decodes v4 and v5 from this description; `tests/sylzvectors.pas` writes vectors for them too (directories `sylz4` and `sylz5`).

## Formats v6 and v7: a window over 64 KiB (frozen at v1.1.0)

**Frozen at tag v1.1.0**: from then on any change is a new format, and these stay as described here. syc writes them only with `--window` (`-w 1`, `2`, `4`, `8` or `16`, in MiB; levels 9 and 10); without it nothing changes. In `.syc` archives and `.sylz` streams they are codec 3, which syc 1.0.1 and earlier refuse ("codec 3 not supported"). The zpaq-std plugins do not have them.

v6 is v4, and v7 is v5, with distances of up to 2^24 (16 MiB) instead of 2^16. Everything in the section above holds, except:

```
block     := mark:u32  hdr:u32  tokens[tokLen]  [offBytes]  offsets[offBytes]  litsection
mark      := 0x70000000 (v6) | 0xF0000000 (v7)
hdr       := as v4 (v6: bit 31 clear) or v5 (v7: bit 31 set), with offBytes for offCount
offBytes  := the size of the offset stream in BYTES (v4 and v5 count offsets), coded as offCount is
offsets   := for each token that takes one, in token order:
             (distance - 1):u16  where the token's entry is near
             (distance - 1):u24  where it is far
entry     := v4's, and bit 12: far offset; only with bit 11 (previous offset) clear
             bits 13-15: 0
```

- **The mark** is a header v4 and v5 forbid (one chunk, no tokens, the update flag), so a decoder of those formats refuses the block. A decoder of v6 and v7 refuses a mark whose bit 31 is not `hdr`'s, and an `hdr` without bit 30.
- **A far token** has 3 offset bytes; its extended match counts from 4, as a near one's. Its distance becomes the previous offset like any other, so a *previous offset* token can reach as far.
- **The table** at the start of a block is v4's built-in one, which has no far entries: a chunk's update brings the ones it uses.
- **The block's size**: the container's codec byte does not promise a big window in every block. syc writes a block of 64 KiB or less, or one that does not fit, in v4 or v5, so a reader of codec 3 takes v2 to v7, each block by its first word.
- **A decoder must also reject** an entry with bits 11 and 12 both set, and a token whose 2 or 3 offset bytes are not all there. The window is not in the block: the farthest a distance can reach is 2^24, and never before the output's start.

**Memory**: a decoder needs no more than for v4 and v5 beyond the output itself, which it reads up to 16 MiB back. To compress, syc's match finder takes 8 bytes per byte of window and thread.

Reference: `tools/sylz_ref.py` decodes v6 and v7 too, and `tools/sylz_cases.py` writes hand-made blocks of them: 13 good ones, each covering one rule, and 12 bad ones a decoder must reject (and a v4 block with a far entry, which v4 forbids). CI checks that every platform it covers, and the Pascal-only build, write the same bytes.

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
