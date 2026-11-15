# syc encryption

**Status: archive format 4 and stream version 6 are frozen at tag v0.10.0**: from then on they never change; a later change is a new format number. syc writes them from v0.10.0 on. The earlier, provisional layouts (archive format 3 and stream version 5, written by syc 0.5.0–0.9.x) are still read, appended to (in their own format) and rekeyed; they are described in [the last section](#archive-format-3-and-stream-version-5-syc-050-09x).

Test vectors (`enc-*` in `syc-vectors.zip`) and the reference reader [`tools/syc_ref.py`](https://github.com/YadeWira/syc/blob/master/tools/syc_ref.py), which decrypts with libsodium and hashlib, not with syc's code, and checks the keyed cutter by cutting every file again. Everything not said here is as in [syc archive format](syc-archive-format) (format 2) and [syc stream format](syc-stream-format) (version 4), which do not change. Little-endian throughout. `‖` is concatenation.

## What it protects, and what it does not

Against someone who has the file but not the password:

- **Hidden**: file contents. In the default mode also the index: names, sizes, dates, attributes, the directory tree, which fragments repeat. With `--visible-names` the index stays readable (`syc l` and `syc i` work without the password) and only the data is hidden.
- **Detected** (exit 3), by anyone who has the password: any change to the data, the index (in both modes), the key record, the header or a version's head; a block moved to another place, version or archive; versions of two copies of an archive spliced together; a stream cut at a block boundary.
- **Not detected without the password**: with `--visible-names`, `syc l` and `syc i` without the password show the index as it is: they can check its CRC, not who wrote it. `syc t` with the password checks it.
- **Not hidden**: the number of versions; each block's sizes (so roughly how much data each version added); the file's total size. With `--visible-names`, the names, sizes, dates and attributes, and so whether a file of a known name and size is there (the fragment ids are keyed, so the contents of a fragment cannot be confirmed from them).
- **Not detected**: an archive cut back to the end of an earlier version reads as an archive with fewer versions (rollback; `syc` says that bytes follow the last complete version when the cut is not exact). Keep a copy of the archive's size, or of its last commit, if that matters.
- **Not a defence against**: a weak password (Argon2id only slows guessing down), a compromised computer, or someone who saw the password.

The code is syc's own (no external library); the algorithms are standard and every primitive is checked against the RFCs' test vectors and against independent implementations (libsodium through PyNaCl, OpenSSL, Python's hashlib). The design was reviewed once (before v0.10.0), not by an outside cryptographer: an outside review is welcome before relying on it.

## Algorithms

| | |
|---|---|
| password → key | **Argon2id** version 1.3 (RFC 9106), output 32 bytes, no secret, no associated data |
| encryption | **XChaCha20-Poly1305** (RFC 8439's ChaCha20-Poly1305 AEAD with HChaCha20's 24-byte nonce, draft-irtf-cfrg-xchacha), tag 16 bytes |
| subkeys, key check, fragment ids, cutter table | **BLAKE2s-256 keyed** (RFC 7693, key 32 bytes) |
| randomness | the system's CSPRNG (Linux `getrandom`, Windows `BCryptGenRandom`) |

## Keys

- **K**, the data key: 32 random bytes per archive or stream, made when it is created. Never derived from the password: the password only unwraps it, so changing the password rewrites ~100 bytes and nothing else.
- **Subkeys**: `Kx = BLAKE2s-256(key = K, message = label)` with the ASCII labels `syc aead`, `syc fragment`, `syc cdc`:
  - `K_aead` encrypts and authenticates the blocks and the index;
  - `K_fragment` keys the fragments' hashes: a fragment's identity is `BLAKE2s-256(key = K_fragment, message = fragment)`; deduplication works as before inside the archive;
  - `K_cdc` makes the cutter's gear table: `gear[4j + i]` = the i-th little-endian u64 of `BLAKE2s-256(key = K_cdc, message = u32 j)`, for j = 0..63 and i = 0..3. The cutting is otherwise as in format 2, so where fragments end does not depend on the contents alone.
- **Key check**: `BLAKE2s-256(key = K, message = "syc key check")`, in the key record, so that a key record opens to one data key only (Poly1305 alone would let a crafted record open to two keys under two passwords).
- **Password**: its UTF-8 bytes as given, 1 to 1024 bytes: no Unicode normalization (the same password typed as NFC and as NFD is two passwords) and no trailing newline (`--password-file` takes the first line without its CR/LF, and without a UTF-8 byte order mark).

## The key record

Right after the header of an archive (8 bytes) or of a stream (7 bytes):

```
keyrec := "SYCK"  flags:u8  reserved:u8[3]  check[32]  slot[2]                 248 bytes
slot   := gen:u32  kdf:u8  lanes:u8  reserved:u16  memKiB:u32  passes:u32    104 bytes
          salt[16]  nonce[24]  wrapped[48]
```

- `flags` bit 0: the archive's index is encrypted (the default mode); 0 with `--visible-names`, and always 0 in a stream. Other bits and `reserved` are zero.
- `check`: the key check above.
- A slot with `gen = 0` is empty (all its bytes zero). A reader tries the non-empty slots, the higher `gen` first (slot 0 first when they are equal), and takes the first that unwraps; after unwrapping, `check` must match the key (else the record is damaged, exit 3).
- `kdf = 1` (Argon2id v1.3); `lanes` = Argon2's p (1–16), `memKiB` = m (8·p .. 4 194 304, i.e. up to 4 GiB), `passes` = t (1–64); `reserved` zero. syc writes p = 1, m = 65536 (64 MiB, `--kdf-mem` changes it), t = 3.
- Since a file can ask for 4 GiB before anything in it can be checked, syc refuses a slot over `--kdf-mem-max` (default 1024 MiB) with exit 4 and a message saying how much it needs.
- `KEK = Argon2id(password, salt, t, m, p, 32 bytes)`; `wrapped = XChaCha20-Poly1305-Encrypt(key = KEK, nonce, plaintext = K, AAD)` (32 bytes of ciphertext, then the 16-byte tag), where `AAD` = every byte of the file before the key record (the header) ‖ the key record's first 40 bytes (through `check`) ‖ the slot's first 16 bytes. The header, the flags, the key check and the Argon2 parameters cannot change without the unwrap failing.
- A new archive or stream fills slot 0 with `gen = 1`. Changing the password (`syc k`) opens a slot with the current password, writes the other slot with the same data key `K` at `gen` = (the higher of the two `gen`s) + 1, flushes the file to the disk, then zeroes the opened slot and flushes again: if interrupted, the old password or the new one opens the file, never neither. Nothing else in the file changes. The new slot keeps the opened one's passes and lanes, and its memory unless `--kdf-mem` sets it. Because `K` does not change, someone who learned it (or kept a copy of the file) while knowing the old password can still read the data: changing the password is not revoking access.
- No slot unwraps: "wrong password, or a damaged key record" (exit 3).

## Archive format 4

```
header := "SYCA"  4  cdcMinLog  cdcAvgLog  cdcMaxLog  keyrec          8 + 248 bytes
vhead  := as in format 2, with time = 0                                20 bytes
block  := rawLen:u32  packed:u32  crc32:u32 (= 0)  nonce[24]  ciphertext[payLen]  tag[16]
end    := 4 zero bytes
index  := "SYCI"  rawLen:u32  packed:u32  crc32:u32  nonce[24]  payload[payLen]  tag[16]
commit := as in format 2
```

- **vhead**: as in format 2, with `time = 0` (a reader refuses another value): the time is in the index. Its 20 bytes are in every block's and the index's AAD, so its number, codec and reserved bytes cannot change.
- **Blocks**: the payload (stored or a sylz block, as `packed` says, `payLen = packed & 0x7FFFFFFF`) is encrypted with `K_aead` and a random nonce; `AAD = "SYCB" ‖ vhead ‖ k:u32 ‖ rawLen:u32 ‖ packed:u32`, where `k` is the block's position in its version (0, 1, …). The tag replaces the CRC, which is zero (a CRC of the plaintext would let a guess be confirmed). A block's size in `blockinfo.bytes` is `12 + 24 + payLen + 16`.
- **end**: four zero bytes (a reader refuses others), as in format 2.
- **Index**: one record in both modes. Its `AAD = "SYCI" ‖ vhead ‖ prevTag ‖ rawLen:u32 ‖ packed:u32`, where `prevTag` is the previous version's index tag (16 zero bytes for version 1): each version is chained to the one before it.
  - Encrypted (flags bit 0 = 1): the payload is encrypted with `K_aead` and that AAD; `crc32` is zero.
  - Readable (`--visible-names`, flags bit 0 = 0): the payload stays as it is, `crc32` is the CRC-32 of the decoded index (as in format 2), and the tag is `XChaCha20-Poly1305-Encrypt(key = K_aead, nonce, plaintext = nothing, AAD ‖ payload)`: it authenticates the AAD followed by the payload.
  - The decoded index (in both modes) is `time:i64 ‖ indexdata`, `indexdata` as in format 2, whose fragment hashes are the keyed ids above.
- `commit` as in format 2. Recovery and appending as in format 2; appending needs the password and keeps the archive's mode.

## Stream version 6

```
stream := "SYZ0"  6  codec:u8  level:u8  keyrec  block*  end
block  := rawLen:u32  packed:u32  crc32:u32 (= 0)  nonce[24]  ciphertext[payLen]  tag[16]
end    := 0:u32  nonce[24]  tag[16]
```

- `keyrec` with flags 0 (a reader refuses others).
- Blocks as in an archive, with `AAD = "SYZB" ‖ k:u64 ‖ rawLen:u32 ‖ packed:u32`, `k` the block's position from 0. The header (version, codec, level) is in the key record's AAD.
- `end` is the encryption of nothing with `AAD = "SYZE" ‖ n:u64`, `n` the number of blocks: a stream cut at a block boundary, or with blocks added, is refused. Nothing follows `end`.
- Decompressing to stdout, the blocks before a damaged or missing `end` have already been written when syc finds it (exit 3); with `-o FILE` the output is removed.

## Command line

- `syc a -p ARCHIVE PATH...`, `syc c -p FILE`: create encrypted (default: index too; `--visible-names` keeps it readable; `--kdf-mem MIB`).
- The password comes from, in order: `-pPASSWORD` / `--password=PASSWORD` (visible to other users in the process list: avoid it), `--password-file FILE` (its first line), the environment variable `SYC_PASSWORD`, else the terminal (without echo; twice when creating). Reading an encrypted file needs no `-p`: the same sources, or the terminal.
- A password given with `-p`, `--password=` or `--password-file` for a file that is **not** encrypted: refused (exit 2), so an unencrypted file put in place of an encrypted one is not taken for it. One only in `SYC_PASSWORD`: a warning when reading, and appending to an unencrypted archive is refused.
- Wrong password: exit 3. No password and no terminal: exit 2. A key needing more memory than `--kdf-mem-max`: exit 4.
- Speed (silesia, 212 MB, level 1): Argon2id at 64 MiB takes ~0.24 s, once per command; the blocks are sealed and opened on the worker threads (XChaCha20-Poly1305 ~470 MB/s a thread on x86-64). `syc a -t 4` 0.73 → 0.93 s, `syc x -t 4` 0.37 → 0.63 s, `syc t -t 4` 0.32 → 0.48 s.

## Archive format 3 and stream version 5 (syc 0.5.0–0.9.x)

The provisional layouts written by syc 0.5.0 to 0.9.x. syc reads them, appends to an archive of format 3 in format 3, and rekeys both with `syc k`; it no longer creates them. They differ from format 4 and version 6 in:

- **Key record** of 216 bytes, without the key check: `"SYCK" flags reserved[3] slot[2]`, the slot's AAD = the header ‖ the record's first 8 bytes ‖ the slot's first 16; `passes` up to 256.
- **Cutter**: the gear table is made as in format 2 but from the splitmix64 state `u64(K_cdc[0..8])` instead of 0x5359434143444331.
- **Archive format 3**: block `AAD = "SYCB" ‖ vnum:u32 ‖ k:u32 ‖ rawLen:u32 ‖ packed:u32` (not the whole vhead); the encrypted index's `AAD = "SYCI" ‖ vnum:u32 ‖ rawLen:u32 ‖ packed:u32` (no chaining); with `--visible-names` the index is a format-2 index record (CRC only, **not authenticated**).
- **Stream version 5**: only the key record differs.

Why they changed (the review before v0.10.0): format 3's readable index could be rewritten by anyone (names, permissions, which fragments make a file) and still pass with the password; its vhead's time, codec and end bytes were not covered; versions of two copies could be spliced; the cutter's table followed from 64 bits; and a key record could be made to open to two keys.
