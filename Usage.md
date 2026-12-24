# Usage

syc is two tools in one program: an **archiver** (`.syc`: files and directories, versions, deduplication) and a **compressor of single files** (`.sylz` streams, gzip/zstd style). `syc h` lists the commands, and `syc h CMD` (or `syc CMD -h`) lists a command's options.

```
syc a [options] ARCHIVE PATH...      add: a new archive, or a new version of one
syc x [options] ARCHIVE [FILTER...]  extract
syc l [options] ARCHIVE [FILTER...]  list
syc i FILE                           an archive's versions, a stream's blocks
syc t [options] [FILE...]            check archives and streams, write nothing
syc c [options] [FILE...]            compress each FILE to FILE.sylz
syc d [options] [FILE...]            decompress each FILE.sylz to FILE
syc k [options] FILE...              change the password of encrypted ones
syc b [options] FILE...              benchmark the codec on each FILE, in memory
syc s                                self-test: does this binary work here?
syc r                                a report to paste into a bug report
```

Each command also answers to its word: `syc add`, `extract`, `list`, `info`, `test`, `compress`, `decompress`, `key`, `bench`, `selftest`, `report`, `help`.

## Options, in general

- **Short and long forms:** `-t 4`, `-t4`, `--threads 4` and `--threads=4` all mean the same.
- **Short options are not grouped:** `-ec` is one option, not `-e -c`.
- **Position:** options may come before or after the operands; `--` ends them.
- **Levels:** `-0` .. `-10`, or `--level N`. The default is 1.
  - 0 and 1 use a single hash;
  - 2 and 3 use two hashes;
  - 4 to 8 use hash chains;
  - 9 and 10 use optimal parsing.
- **`-ec`** (extra compression): literals are Huffman-coded (sylz format v5; v3 with `-F 2`).
  - Smaller output, about 2/3 of the decoding speed.
  - Levels 0..10: 0–8 parse as v2's levels 2–10, while 9 and 10 price each literal by its code.
- **`-F N`, `--format N`**: the sylz block format. **4 is the default since 0.9.0** (5 with `-ec`): smaller and faster to compress and to decompress than 2 (3 with `-ec`), and read by syc 0.7.0 and later; `-F 2` writes v2 (v3 with `-ec`), which every syc since 0.2.14 reads. See [sylz format](sylz-format).
- **`-w MIB`, `--window MIB`** (for 1.1.0, not released yet; `a`, `c`, `b`): look for repeats up to 1, 2, 4, 8 or 16 MiB back instead of 64 KiB. Smaller output, slower both ways, and more memory to compress.
  - Only with levels 9 (the default with `-w`) and 10, with or without `-ec`; not with `-F 2`.
  - The block has to be at least as big as the window: `-w 8` or `-w 16` raise the default of `syc c`, and a smaller `-b` is refused.
  - **syc 1.0.1 and earlier cannot read the result.**
- **`-t N`:** N threads, default 1. The output is the same bytes whatever N.
- **`-q` / `-v`:** only errors / more detail (`a` and `x` name each entry).
- **`--progress` / `--no-progress`:** a progress bar on stderr (percent, bytes, speed, time left). By default it appears when stderr is a terminal.
- **`--stats`** (`a`, `x`, `c`, `d`, `t`): at the end, bytes in and out, ratio, time, speed, threads and peak memory.
- **`--color auto|always|never`:** colours for errors, warnings and headings; `auto` (the default) uses them on a terminal and honours `NO_COLOR`.
- **`--debug`:** when something fails, also print what kind of error it was and where (file, block, offset), and how long each phase took. Add it when reporting a problem.
- **`--paths auto|c|pascal`** (or `SYC_PATHS`): which code paths run. syc has assembler and C versions of its hot loops next to the Pascal reference ones; `--paths pascal` uses only those, which tells a fast-path bug from a format one.

## Archives

```sh
syc a backup.syc docs/ photos/       # a new archive
syc a backup.syc docs/ photos/       # later: a new version with what changed
syc l backup.syc                     # what is in it (the last version)
syc l -l backup.syc docs/            # with permissions, size, date; only under docs/
syc l --all backup.syc docs/a.txt    # every version of a path
syc l --null backup.syc | xargs -0 ...   # for scripts: entries end with NUL
syc i backup.syc                     # one line per version
syc t -t 4 backup.syc                # check everything
syc x backup.syc -o restore/         # extract everything under restore/
syc x backup.syc 'docs/**.txt'       # only what a filter selects
syc x -u 3 backup.syc -o v3/         # as it was in version 3
syc x -u 2026-10-24T18:00 backup.syc # as it was at that date (local time)
syc x -O backup.syc docs/a.txt > a.txt   # one file to stdout
syc a - docs/ | ssh host 'cat > docs.syc'  # a new archive to stdout
ssh host 'cat docs.syc' | syc x -       # an archive from stdin
```

### syc a

- **Paths:** each PATH is added recursively. Paths are stored as given, relative.
  - A leading `/` or drive letter is dropped.
  - A path with `..` is refused; use `-C DIR` to start from another directory.
- **A new archive** is written to `ARCHIVE.syc-partial` and renamed when complete. The temporary file is created new (never through a symlink or over a file already there: then `ARCHIVE.1.syc-partial`, and so on), and Ctrl-C, `kill` or a closed terminal delete it.
- **An existing archive gets a new version** with what changed since its last version:
  - An entry whose type, size, mtime, attributes, owner and link target are unchanged is not read again. As in zpaq, a change that keeps size and mtime is not seen.
  - A path that was under one of the PATHs and is gone is marked deleted in the new version; older versions keep it. `--no-delete` keeps it in the new version too.
  - Paths that are excluded or could not be read are never marked deleted. A PATH given that does not exist any more is not marked deleted either (it warns, exit 1): `syc a` marks deletions under the PATHs it can read.
  - If nothing changed, no version is written.
- **Files that cannot be read:** one that does not open or fails at its first read (no permission, a special file) is skipped with a warning (exit 1). A read that fails halfway through a file stops `syc a` with exit 4 and leaves the archive as it was, rather than storing the file cut short.
- **One `syc a` at a time:** appending locks the archive (Linux and Windows); a second `syc a` on it exits with 4 (“another syc is adding to it”). On macOS there is no lock: do not run two at once.
- **Deduplication:** files are cut into content-defined fragments (16 KiB / 64 KiB / 512 KiB) identified by BLAKE2s-256. A fragment already in the archive, from any version or file, is not stored again. `--no-dedup` turns this off for one version.
- **Blocks:** new fragments are packed in solid blocks (`-b MIB`, default 16) compressed at the level given.
- **Exclusions:** `-X PATTERN` skips matches, and the option can be repeated.
  - `*` and `?` match within a name, `**` across directories.
  - A pattern without `/` matches names; with `/`, whole paths, written as the archive stores them: `./a/b/`, `/a/b` and `a/b` are the same pattern.
- **Interrupted `syc a`:** a power cut or a full disk leaves bytes after the last complete version. Readers ignore them with a warning (exit 1), and the next `syc a` cuts them. Old versions are never rewritten.

### syc x

- **What is extracted:** everything, or what the FILTERs select. A filter is a path, a directory (with everything under it), or a pattern as in `-X`; `.` is everything, and a filter with `..` is refused (exit 2). `-X` excludes.
- **Destination:** `-o DIR`, by default the current directory.
- **An existing file is left in place** with a warning (exit 1): the first five are named, then how many more (`-v` names them all). `-f` replaces it, and `--skip` leaves it silently. On a file system that ignores case, two names of the archive that differ only in case are one file: the second is skipped, as existing.
- **Integrity:** each fragment is checked against its BLAKE2s-256 as it is extracted. Damage stops with exit 3, and no partial file is left.
- **Metadata restored:** mtime (to the nanosecond on Linux), permissions (`--no-perms` skips them), symlinks, empty directories, and Windows attributes. The owner is restored only when running as root (`--no-owner` skips it).
- **Symlinks:** syc never writes through a symlink. The archive's symlinks are made after every file; a directory on the way that is already a symlink makes syc skip the entry, and so does a directory entry where a symlink is (its permissions would land on the link's target). Each file is written to a temporary name created new, then renamed.
- **Names Windows cannot take as they are** (only on Windows): a name with `\ : * ? " < > |` or a control character, ending with a dot or a space, or a device name (`CON`, `NUL`, `COM1`, `nul.txt`...) is skipped with a warning (exit 1). Linux allows such names; on Windows `..\x`, `C:\x` or `a:b` would otherwise land outside the destination or in a data stream.

### stdin and stdout

- **Reading from stdin:** `x -`, `l -`, `i -` and `t -` read an archive through a temporary copy, because the index of each version comes after its data. `syc i` reads a `.sylz` stream from a file only.
- **Writing to stdout:** `a -` writes a new archive; appending needs a file.

## Encryption (-p)

```sh
syc a -p backup.syc docs/             # asks for the password twice, without echo
syc a -p --visible-names b.syc docs/  # the data encrypted, names and sizes listable
syc l backup.syc                      # asks for it (or -pPASSWORD, --password-file, SYC_PASSWORD)
syc x --password-file key.txt backup.syc -o restore/
syc c -p secret.bin                   # an encrypted .sylz stream
SYC_PASSWORD=... syc d secret.bin.sylz
```

- **Algorithms:** XChaCha20-Poly1305 for the data and the index, with a key from Argon2id (64 MiB by default; `--kdf-mem MIB` when creating).
- **Hidden in the default mode:** contents, names, sizes, dates, attributes and the directory tree. With `--visible-names` (chosen when the archive is created) only the data is hidden, and `syc l` / `syc i` work without the password.
- **Detected** (with the password): any change, also to a readable index; a block moved or swapped; versions of two copies spliced; a stream cut short. All of these exit with 3, and so does a wrong password. Without the password, `syc l` / `syc i` on a `--visible-names` archive cannot tell who wrote its index: `syc t` with the password does.
- **Not hidden:**
  - the number of versions;
  - each block's size, and with it roughly how much each version added;
  - an archive cut back to an earlier version (it reads as one with fewer versions).
- **Where the password comes from**, in order:
  1. `-pPASSWORD` / `--password=PASSWORD` (other users can see it in the process list: avoid it);
  2. `--password-file FILE` (its first line);
  3. `SYC_PASSWORD`;
  4. else the terminal.

  Reading never needs `-p`. With no password and no terminal, syc exits with 2.
- **A password for a file that is not encrypted** (`-p`, `--password-file`) is refused (exit 2), so a plain file put in place of an encrypted one is not taken for it; with several FILEs, the others are still done. With only `SYC_PASSWORD` set, reading warns and adding a version is refused.
- **`--password` takes no value:** it says “encrypt” (and asks for the password). `--password SECRET out.syc` would make an archive named `SECRET`: give a value as `--password=SECRET` or `-pSECRET`.
- **`--kdf-mem` over 1024 MiB:** readers refuse such a key unless given `--kdf-mem-max` as large; syc warns when it creates one.
- **Memory:** a file whose key needs more than 1024 MiB is refused (exit 4) unless `--kdf-mem-max MIB` allows it: a damaged or hostile file could otherwise ask for 4 GiB.
- **Adding a version** to an encrypted archive needs its password and keeps its mode. A plain archive cannot get a password added to it.
- **Changing the password: `syc k`** (below).
- **Formats:** syc 0.10.0 and later write archive format 4 and stream version 6 (frozen). Encrypted files written by syc 0.5.0–0.9.x (format 3, version 5) are still read, appended to and rekeyed, but syc no longer creates them; their readable index (`--visible-names`) is not authenticated, so recreate such archives (`syc x`, then `syc a -p`) if that matters.
- **The code is syc's own.** The algorithms are standard, and the code is checked against the RFCs' test vectors and against libsodium, OpenSSL and hashlib. An outside review is still welcome before relying on it for anything critical. Format: [syc encryption](syc-encryption).

### syc k: a new password

```sh
syc k backup.syc                      # asks for the current one, then the new one twice
syc k -pOLD --new-password-file new.txt backup.syc secret.bin.sylz
SYC_PASSWORD=... SYC_NEW_PASSWORD=... syc k backup.syc
```

- Archives and streams, in place: the data is not recompressed or encrypted again, so the time is three Argon2id runs whatever the size (under a second at 64 MiB on a recent PC). The data key stays the same and is wrapped again with the new password; only the key record at the start of the file changes (248 bytes; 216 in the earlier format).
- **Safe if interrupted:** syc writes the new password into the key record's free slot and flushes the file to the disk. Only then does it erase the old slot and flush again. A crash or power cut in between leaves a file that opens with the old password or the new one, never neither.
- **The new password comes from**, in order: `--new-password=PASSWORD` (visible to other users, like `-p`), `--new-password-file FILE`, `SYC_NEW_PASSWORD`, else the terminal (twice). The current one comes from the usual sources (`-pPASSWORD`, `--password-file`, `SYC_PASSWORD`, the terminal). With several FILEs, the same two passwords serve them all.
- `--kdf-mem MIB` sets Argon2id's memory for the new password (default: the current one's; its passes and lanes are kept).
- **Exits:** a wrong current password exits with 3 and leaves the file as it was; a file that is not encrypted exits with 2; stdin is refused (2).
- **What it cannot do:** anyone who had the old password and a copy of the file (or of its data key) can still read that copy, and the data key, unchanged, still opens the new file's data. To lock out a person who knew the old password, recompress: `syc x`, then `syc a -p` into a new archive.

## Single files: syc c / d

```sh
syc c -6 big.log                 # -> big.log.sylz (the input stays; --rm deletes it)
syc d big.log.sylz               # -> big.log
syc c -o out.sylz in.bin         # an explicit output
tar c dir | syc c > dir.tar.sylz # no FILE: stdin -> stdout
syc d -O dir.tar.sylz | tar x
syc c a b c                      # several files, each to its own .sylz
```

- **Existing output:** an existing output is skipped with a warning; `-f` overwrites it. An output that is a directory is skipped before any work.
- **Permissions:** the output gets the input's permissions, as with gzip (a private file stays private).
- **Partial output:** the output is written to `OUTPUT.syc-partial` (created new, never through a symlink) and renamed when complete; an error, Ctrl-C or `kill` deletes it.
- **One stream to stdout:** `syc c -O` takes one input (two streams one after the other are not a stream: `syc d` refuses what follows the first one's end). `syc d -O a.sylz b.sylz` writes both, one after the other.
- **Read errors** (a bad disk, a directory given as input) are I/O errors, exit 4: the input is never taken as ending early.
- **Terminals:** `c` does not write compressed data to a terminal unless `-f` is given, and no command reads its input from a terminal.
- **Blocks:** `-b MIB` sets the block size (default 4); each block carries a CRC-32 (encrypted: an authentication tag instead, and the CRC field is 0).

### Bare sylz blocks: --raw

```sh
syc c --raw -9 data.bin            # -> data.bin.sylzraw: one sylz v2 block
syc c --raw -ec -9 data.bin        # the same in format v3
syc d --raw --size 123456 data.bin.sylzraw   # back: the decoded size must be given
syc t --raw --size 123456 data.bin.sylzraw
```

- **What it writes:** one [sylz block](sylz-format) exactly as the zpaq-std plugins' `compress()` writes it, with no header, sizes or CRC-32.
- **Size limit:** the input can be up to 512 MiB.
- **Decoding:** the block does not hold its decoded size, so `d` and `t` need `--size`. `c` prints that size.
- **Checking:** a wrong size or a damaged block is refused (exit 3), but nothing checks the data itself: there is no CRC.
- **What it is for:** feeding or testing other sylz decoders. For files, the `.sylz` stream is the safer choice.

## For bug reports and development: syc r, s, b

- **`syc r`** prints what a bug report needs: the syc version and commit, the compiler and target, which code paths were built and which this CPU uses, the system, CPU and memory, the `SYC_*` variables that are set (names only, never their values) and the self-test's result. Paste it into the issue: <https://github.com/YadeWira/syc/issues>.
- **`syc s`** runs the self-test on its own: the codec at every level and format through each code path (they must write the same bytes), damaged blocks (they must be refused), the checksums, hashes and ciphers against known answers, and a stream and an archive written, checked and read back. About ten seconds on a 2016 server core; exit 0, or 4 with the failed checks named.
- **`syc b FILE...`** benchmarks the codec on each file, in memory, one thread: compressed size, ratio, compression and decompression speed per level, with the round trip checked.

```sh
syc b data.bin                      # every level
syc b --levels 1,4,9 data.bin       # some (or a range: 0-10)
syc b -ec --time 3 data.bin         # format v5, at least 3 s per measurement
syc b -F 2 data.bin                 # format v2 (-F 2 -ec: v3)
syc i -v file.sylz                  # a stream's header and every block
```

## Exit status

| status | meaning |
|---|---|
| 0 | ok |
| 1 | finished, but something was skipped or unreadable (an existing file, an unreadable input, bytes after the last complete version) |
| 2 | usage: unknown option, bad value, missing operand |
| 3 | corrupt data: a checksum, a hash or the structure is wrong |
| 4 | I/O error or out of memory |

## What stays the same (for scripts)

From v1.0.0, every 1.x release keeps the following. syc keeps it already from v0.10.0. File formats have their own promise in [Versioning and releases](Versioning-and-releases#compatibility).

- **Commands:** `a` (`add`), `x` (`extract`), `l` (`list`), `c` (`compress`), `d` (`decompress`), `t` (`test`), `i` (`info`), `k` (`key`), `b` (`bench`), `s` (`selftest`), `r` (`report`), `h` (help). They are not renamed or removed, and do not change meaning.
- **Options:** every option that `syc h CMD` lists keeps its name and its meaning. New options may come. An option could become deprecated (still accepted, with a warning) but is not removed before 2.0.
- **Exit status:** the table above, 0 to 4.
- **Environment:** `SYC_PASSWORD`, `SYC_NEW_PASSWORD`, `SYC_PATHS` and `NO_COLOR`. The `SYLZ_*` variables are for development and may change.
- **Output that scripts read:**
  - the data on stdout (`c -O`, `d -O`, `x -O`, an archive written to `-`);
  - `syc l` into a pipe or a file: one entry per line in UTF-8, as the archive stores it (`/` between names, no leading `/`; on Windows lines end with CR LF):
    - a file: its path;
    - a directory: its path and a final `/`;
    - a symbolic link: `PATH -> TARGET`;
  - `--null`: the same entries, each ending with a NUL byte instead of a newline (no colours);
  - `-l`: each line is `MODE SIZE DATE TIME PATH`, separated by spaces:
    - `MODE` is 10 characters: the type (`-`, `d`, `l`), then permissions as `ls -l` shows them for files from Unix, or `RHSA` (read-only, hidden, system, archive, `-` when not set) and five spaces for files from Windows;
    - `SIZE` is in bytes, right-aligned;
    - `DATE TIME` is `YYYY-MM-DD HH:MM` in local time;
  - `--all`: each line starts with the version's number, and deletions end with `  (deleted)` (with `-l` too, a deletion has no MODE, SIZE or DATE: `NUMBER  PATH  (deleted)`).
  - a name can hold ` -> `, so a symlink's line (`PATH -> TARGET`) cannot always be split back, with `--null` too: to tell links from files, use `-l` (MODE starts with `l`).
- **Exit status 4 when stdout cannot be written** (a full disk), for every command.
- **May change in a minor release** (always said in its release notes):
  - the defaults: level, block size, sylz format, threads, `--kdf-mem`, `--kdf-mem-max`;
  - everything meant for people:
    - what `syc l` prints on a terminal (colours, rounded sizes, the total line, and names with control characters or bytes that are not UTF-8 shown as `\xNN`);
    - the output of `i`, `b`, `s` and `r`;
    - progress bars, messages and their wording on stderr (on a terminal that shows Unicode: `✓`, `⚠`, `✗`, `→`, `·` and a `━` bar; elsewhere, and into pipes and files, ASCII);
    - what `--stats` and `--debug` show.

## Windows notes

- **Names:** Unicode names work. The archive stores paths as UTF-8, and what syc writes to stdout and stderr is UTF-8, into a pipe or a file too.
- **Long paths:** paths longer than 260 characters are read and extracted (with the `\\?\` prefix), without the `LongPathsEnabled` setting.
- **Names from Unix that Windows cannot take** are skipped when extracting: see [syc x](#syc-x).
- **Attributes:** read-only, hidden, system and archive are kept.
- **Symlinks:** file and directory symlinks are stored and recreated. Making one needs developer mode or administrator rights; without them syc warns and exits with 1. Junctions are skipped.
- **Archives from Unix:** extract with times and symlinks. Unix permissions become read-only when nobody may write.
