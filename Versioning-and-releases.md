# Versioning and releases

| line | language | where | state |
|---|---|---|---|
| **v0.10.x** | Free Pascal | repository root | current: encrypted formats frozen (archive format 4, stream version 6) |
| v0.9.x | Free Pascal | repository root | sylz format v4 (v5 with `-ec`) the default; last release v0.9.0 |
| v0.8.x | Free Pascal | repository root | sylz formats v4 and v5 frozen; zpaq-std codecs sylz4 and sylz5; last release v0.8.0 |
| v0.7.x | Free Pascal | repository root | sylz formats v4 and v5 (provisional) better than v2 and v3; 32-bit decoder fixes; last release v0.7.0 |
| v0.6.x | Free Pascal | repository root | sylz formats v4 and v5 (first, provisional), commands for developing and reporting; last release v0.6.0 |
| v0.5.x | Free Pascal | repository root | encryption (provisional formats), Linux x86 and macOS arm64; last release v0.5.4 |
| v0.4.x | Free Pascal | repository root | archive and stream formats frozen; last release v0.4.2 |
| v0.3.x | Free Pascal | repository root | the real command line, the archiver (from v0.3.1); last release v0.3.4 |
| v0.2.x | Free Pascal | repository root | the codec, sylz formats v2 and v3; last release v0.2.14 |
| v0.1.x | Rust | `legacy/rust/` | frozen; last release v0.1.29 |

- **Every release is a pre-release until v1.0.0.** That includes all the v0.1.x ones.
- Formats are frozen one by one, each at a tag, when they are ready: sylz v2 (v0.2.2), sylz v3 (v0.2.14), the archive format 2 and the stream version 4 (v0.4.0), sylz v4 and v5 (v0.8.0), the encrypted archive format 4 and stream version 6 (v0.10.0; the provisional format 3 and version 5 of v0.5.0–0.9.x are still read). A frozen format never changes: a change is a new format number, and readers keep reading the old ones. Before its freeze a format may change between pre-releases.
- The v0.1.x releases carry Linux x86-64 and Windows x86-64 binaries; v0.1.29 adds a Windows 7 32-bit build.
- From v0.2.1 the releases carry Linux x86-64 and arm64, Windows x86-64 and 32-bit binaries; from v0.2.2 also the zpaq-std plugin for the same four. From v0.5.2 also Linux x86 (32-bit) and macOS arm64 (built by CI) binaries of the CLI and the benchmark.
- Since v0.5.1 every target writes the same bytes; since v0.5.2 CI checks it on every push.
- **sylz block formats are frozen per tag** once anything outside syc depends on them: format v2 at v0.2.2 (zpaq-std's `-ma:sylz`); v3 at v0.2.14; v4 and v5 at v0.8.0. A change after that is a new format version, never an edit of a frozen one. Format v3 (`-ec`) was frozen at v0.2.14 (zpaq-std's `-ma:sylzec`). Formats v4 and v5 (`--format 4`) were provisional in v0.6.0-0.7.0 and are frozen at v0.8.0 in 0.7.0's layout (0.6.0's earlier layout is not read). In streams and archives they are codec 2, which versions before 0.6.0 refuse by name.
- Compressor output is not frozen: a level may write different (equally valid) bytes in a later version, as levels 0–2 did in v0.2.5 and 2–3 in v0.2.6.
