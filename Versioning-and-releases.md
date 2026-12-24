# Versioning and releases

| line | language | where | state |
|---|---|---|---|
| **v1.x** | Free Pascal | repository root | current: the first stable line (1.0.0, 2026-11-17); last release v1.1.0, which adds `--window` (v1.0.1 fixed archives made with `-t 2` and up); the command line, the output scripts read and the formats stay through 1.x |
| v0.10.x | Free Pascal | repository root | encrypted formats frozen (archive format 4, stream version 6); last release v0.10.3 |
| v0.9.x | Free Pascal | repository root | sylz format v4 (v5 with `-ec`) the default; last release v0.9.0 |
| v0.8.x | Free Pascal | repository root | sylz formats v4 and v5 frozen; zpaq-std codecs sylz4 and sylz5; last release v0.8.0 |
| v0.7.x | Free Pascal | repository root | sylz formats v4 and v5 (provisional) better than v2 and v3; 32-bit decoder fixes; last release v0.7.0 |
| v0.6.x | Free Pascal | repository root | sylz formats v4 and v5 (first, provisional), commands for developing and reporting; last release v0.6.0 |
| v0.5.x | Free Pascal | repository root | encryption (provisional formats), Linux x86 and macOS arm64; last release v0.5.4 |
| v0.4.x | Free Pascal | repository root | archive and stream formats frozen; last release v0.4.2 |
| v0.3.x | Free Pascal | repository root | the real command line, the archiver (from v0.3.1); last release v0.3.4 |
| v0.2.x | Free Pascal | repository root | the codec, sylz formats v2 and v3; last release v0.2.14 |
| v0.1.x | Rust | `legacy/rust/` | frozen; last release v0.1.29 |

- **Every release before v1.0.0 was a pre-release**, the v0.1.x ones included. From v1.0.0 releases are stable: a minor release (1.1, 1.2) adds, a patch release (1.0.1) fixes; neither removes a command, an option or a format.
- Formats are frozen one by one, each at a tag, when they are ready: sylz v2 (v0.2.2), sylz v3 (v0.2.14), the archive format 2 and the stream version 4 (v0.4.0), sylz v4 and v5 (v0.8.0), the encrypted archive format 4 and stream version 6 (v0.10.0; the provisional format 3 and version 5 of v0.5.0–0.9.x are still read), sylz v6 and v7 (v1.1.0). A frozen format never changes: a change is a new format number, and readers keep reading the old ones. Before its freeze a format may change between pre-releases.
- The v0.1.x releases carry Linux x86-64 and Windows x86-64 binaries; v0.1.29 adds a Windows 7 32-bit build.
- From v0.2.1 the releases carry Linux x86-64 and arm64, Windows x86-64 and 32-bit binaries; from v0.2.2 also the zpaq-std plugin for the same four. From v0.5.2 also Linux x86 (32-bit) and macOS arm64 (built by CI) binaries of the CLI and the benchmark. After v1.0.1 macOS support is theoretical, untested, and a release may come without its binaries.
- Since v0.5.1 every target writes the same bytes; since v0.5.2 CI checks it on every push.
- **sylz block formats are frozen per tag** once anything outside syc depends on them: format v2 at v0.2.2 (zpaq-std's `-ma:sylz`); v3 at v0.2.14; v4 and v5 at v0.8.0; v6 and v7 at v1.1.0. A change after that is a new format version, never an edit of a frozen one. Format v3 (`-ec`) was frozen at v0.2.14 (zpaq-std's `-ma:sylzec`). Formats v4 and v5 (`--format 4`) were provisional in v0.6.0-0.7.0 and are frozen at v0.8.0 in 0.7.0's layout (0.6.0's earlier layout is not read). In streams and archives they are codec 2, which versions before 0.6.0 refuse by name.
- Compressor output is not frozen: a level may write different (equally valid) bytes in a later version, as levels 0–2 did in v0.2.5 and 2–3 in v0.2.6.

## Compatibility

What syc promises about the files it writes. It holds from v1.0.0 on; syc has kept it since v0.4.0, and CI checks it on every push.

**1. Every later syc reads what an earlier one wrote.** Every syc from 1.0.0 on reads everything written by syc 0.2.2 and later:

| file | formats | written by |
|---|---|---|
| `.sylz` stream | version 1 (sylz v2 blocks) | 0.2.2–0.2.4 |
| | version 2 (v3 chunks of mode 1) | 0.2.5–0.2.13 |
| | version 3 (v3 chunks of mode 2) | 0.2.14–0.3.4 |
| | version 4 (a codec byte: 1 = sylz v2/v3; 2 = sylz v2–v5, from 0.7.0; 3 = sylz v2–v7, `--window`, from 1.1.0) | 0.4.0 on |
| | version 5 (encrypted, provisional) | 0.5.0–0.9.x |
| | version 6 (encrypted) | 0.10.0 on |
| `.syc` archive | format 1 | 0.3.1–0.3.4 |
| | format 2 (codec 1, or 2 from 0.7.0; 3, `--window`, from 1.1.0) | 0.4.0 on |
| | format 3 (encrypted, provisional) | 0.5.0–0.9.x |
| | format 4 (encrypted) | 0.10.0 on |
| bare sylz block (`--raw`, the zpaq-std plugin) | v2, v3, v4, v5 | v2 from 0.2.2, v3 from 0.2.5 (frozen at 0.2.14), v4/v5 from 0.7.0 |

- **No format is dropped within 1.x.** Reading of a format could only be dropped in a major version (2.0), and only after one minor release that announces it.
- **Not read**, now or ever (they predate the promise):
  - sylz v1 and stream version 0 (syc 0.2.0–0.2.1);
  - the v4/v5 layout that syc 0.6.0 wrote before those formats were frozen;
  - the Rust syc's archives (v0.1.x).

**2. A frozen format never changes.** Its bytes mean the same thing in every later version. Anything new is a new format number, or a new codec number within a format, and an older syc refuses an unknown number by name ("format N not supported by syc X.Y"). It never misreads it.

**3. Appending keeps the archive's format.** `syc a` on an existing archive writes the new version in that archive's format and mode: format 1, 2, 3 or 4, encrypted or not, with a readable index or not.

**4. What is not promised:**

- **Reading newer files with an older syc.** A syc reads the formats it knows. When the default changes, files written by default may need a newer syc to read them. For example, sylz v4 became the default in v0.9.0, and syc before 0.7.0 cannot read it. Every default change is said in the release notes. The older formats stay writable with an option (`-F 2` for sylz v2/v3), except the provisional encrypted ones (format 3, version 5), which syc no longer creates.
- **Byte-for-byte output.** A level may write different, equally valid bytes in a later version. Every target writes the same bytes for the same version and options.

**How it is checked:**

- **`tests/compat/`** holds streams and archives written once by the released binaries of syc 0.2.2, 0.2.5, 0.2.13, 0.2.14, 0.3.4, 0.4.2, 0.5.4, 0.7.0, 0.8.0 and 0.9.0, covering each format above. Each archive has two versions; some streams and archives are encrypted. CI reads every one of them on every platform, compares the files (contents and modification times), version by version, against their manifest, and has the reference reader read them too.
- **`tests/enc3/`** holds 0.9.0's encrypted files. CI also appends to them and changes their password.
- **Test vectors and reference readers** written from the format pages: [`tools/syc_ref.py`](https://github.com/YadeWira/syc/blob/master/tools/syc_ref.py) and `tools/sylz_ref.py`, with `tools/sylz_cases.py`.
