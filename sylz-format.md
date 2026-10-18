# sylz format

Format **v1**. One block per call: the caller stores the decoded size (the CLI's container does). Little-endian throughout.

```
block    := ctrlLen:u32  control[ctrlLen]  literals[...]
control  := sequence*
sequence := token  offset:u16  [literal-length-ext]  [match-length-ext]
token    := bits 7..5  literal length 0..6;  7 = extended
            bits 4..0  match length - 4, 0..30;  31 = extended
offset   := distance - 1   (distances 1..65536)
ext      := bytes added to the field's maximum (7 or 31); a byte of 255
            means another byte follows
```

Each sequence takes its literals from the front of the literal stream, then copies its match. Whatever is left in the literal stream after the last sequence is the end of the block. A block with no matches is a header with `ctrlLen = 0` followed by the data.

## Why two streams

In a single interleaved stream (LZ4's layout) the next token sits after the current sequence's literals, so the decoder can't load it before it knows the literal length. With a separate control stream the next token is always 3 bytes on (plus the occasional extension), so consecutive sequences overlap in the CPU. This is the idea misa77's light format is built on.

## Why 3 + 5 bits

Measured on silesia.tar with the v0 parser (`bench/sylzstats`):

| | level 1 | level 9 |
|---|---|---|
| sequences with 0..6 literals | 94.5% | 92.8% |
| matches of 4..34 bytes (5 bits) | 97.3% | 94.9% |
| matches of 4..18 bytes (LZ4's 4 bits) | 92.6% | 86.5% |
| offsets under 16 | 2.3% | 1.6% |
| offset equal to the previous one | 2.6% | 4.6% |

- Short offsets stay allowed: they are rare, so the decoder's branch for them is cheap.
- No repeat-offset code: with a fixed 3-byte control entry it would save nothing. Left for a later format with entropy coding.
- 11–21% of offsets are in the top 32 KiB of the window, so the high levels would gain from a larger window: a later "heavy" format.

## Decoding safely

The decoder never reads or writes out of bounds on corrupt input and returns -1. It runs a fast loop with unchecked wide copies while every stream is at least a margin away from its end (control 3, literals 16, output 64 bytes), and an exact, fully checked loop for the tail and for any sequence that doesn't fit the margins.

## History

v0 was byte-compatible with the LZ4 block format: a calibration step, so the Pascal decoder could be timed against the C one on identical streams (it ran at 72–76% of C). It is in git history before v1.
