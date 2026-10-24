# Versioning and releases

| line | language | where | state |
|---|---|---|---|
| **v0.3.x** | Free Pascal | repository root | current: the real command line, the archiver (from v0.3.1) |
| v0.2.x | Free Pascal | repository root | the codec, sylz formats v2 and v3; last release v0.2.14 |
| v0.1.x | Rust | `legacy/rust/` | frozen; last release v0.1.29 |

- **Every release is a pre-release until v1.0.0.** That includes all the v0.1.x ones.
- Formats are not stable before v1.0.0: data written by one version may not open with the next. The CLI's container says so in its magic (`SYZ0`), and refuses versions it doesn't know.
- The v0.1.x releases carry Linux x86-64 and Windows x86-64 binaries; v0.1.29 adds a Windows 7 32-bit build.
- From v0.2.1 the v0.2.x releases carry Linux x86-64 and arm64, Windows x86-64 and 32-bit binaries; from v0.2.2 also the zpaq-std plugin for the same four.
- **sylz block formats are frozen per tag** once anything outside syc depends on them: format v2 at v0.2.2 (zpaq-std's `-ma:sylz`). A change after that is a new format version, never an edit of a frozen one. Format v3 (`-ec`) is experimental and not frozen: it may still change, and only syc writes it.
- Compressor output is not frozen: a level may write different (equally valid) bytes in a later version, as levels 0–2 did in v0.2.5 and 2–3 in v0.2.6.
