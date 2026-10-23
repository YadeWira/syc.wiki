# Building

Free Pascal 3.2.2 (other 3.2.x should work).

```sh
./build.sh                    # out/syc, out/sylzbench
./build.sh -Twin64            # Windows x86-64, needs FPC's win64 units
./build.sh -dSYLZ_PUREPASCAL  # no assembler: the Pascal paths only
```

`build.sh` passes its arguments to `fpc`. Units go to `out/units`.

## Cross compilers (Windows 32-bit, Linux arm64)

The release builds come from an x86-64 Linux host with FPC 3.2.2 cross compilers built from source, no system install needed. On Debian, `fpc-source` ships without the generated Makefiles and a few files, so:

```sh
cp -r /usr/share/fpcsrc/3.2.2 src && cd src

# compiler: Makefiles, messages
(cd compiler && fpcmake -Tall)
(cd rtl && fpcmake -Tall -r)
mkdir -p compiler/msg && cp /usr/lib/x86_64-linux-gnu/fpc/3.2.2/msg/*.msg compiler/msg/
(cd compiler && ppcx64 utils/msg2inc.pp -FEutils && ./utils/msg2inc msg/errore.msg msg msg)

# cross compilers: PPC_TARGET = the CPU they generate code for
make -C compiler compiler PPC_TARGET=i386    FPC=/usr/bin/ppcx64   # -> compiler/ppc386
make -C compiler compiler PPC_TARGET=aarch64 FPC=/usr/bin/ppcx64   # -> compiler/ppca64

# rtl/<cpu>/makefile.cpu is missing too: it only lists the CPU's .inc files
for c in i386 aarch64; do
  printf 'CPUNAMES=%s\nCPUINCNAMES=$(addsuffix .inc,$(CPUNAMES))\n' \
    "$(cd rtl/$c && ls *.inc | sed 's/\.inc$//' | tr '\n' ' ')" > rtl/$c/makefile.cpu
done

# rtl/linux/aarch64/*prt0.as (start-up code) is missing: take it from the
# release_3_2_2 tag of https://gitlab.com/freepascal.org/fpc/source

make -C rtl/win32 all FPC=$PWD/compiler/ppc386 OS_TARGET=win32 CPU_TARGET=i386
make -C rtl/linux all FPC=$PWD/compiler/ppca64 OS_TARGET=linux CPU_TARGET=aarch64 \
  BINUTILSPREFIX=aarch64-linux-gnu-
```

Then, from the syc checkout:

```sh
FPC=$SRC/compiler/ppc386 ./build.sh -Twin32 -Fu$SRC/rtl/units/i386-win32
FPC=$SRC/compiler/ppca64 ./build.sh -XPaarch64-linux-gnu- -Fu$SRC/rtl/units/aarch64-linux
```

Win32 links with FPC's internal linker; arm64 needs `aarch64-linux-gnu-as` and `-ld` (Debian `binutils-aarch64-linux-gnu`). The arm64 binaries are static and run on an x86-64 host through qemu-user, which is how the fuzzer is run for arm64.

On 32-bit targets levels 0–3 hash with 32-bit multiplies only (levels 0–1 on 4 bytes instead of 6; levels 2–3's long table on two overlapping 4-byte words), since a 64-bit multiply is costly there, so their output differs from the 64-bit builds; every build reads every other's files. arm64 and x86-64 write identical bytes.

## C

The C part (`src/sylzc.c`: the decoder and every level's compressor for 32-bit Windows and arm64, where there is no assembler; on x86_64 the parse of levels 4–8, the candidate pass and DP of levels 9–10) is compiled by `build-c.sh` with the target's C compiler, which `build.sh` and `plugin/build.sh` pick from the fpc options: `gcc` (Linux x86-64; `-fPIC` with `-Cg`), `x86_64-w64-mingw32-gcc` (`-Twin64`), `i686-w64-mingw32-gcc` (`-Twin32`), `aarch64-linux-gnu-gcc` (`-XPaarch64-linux-gnu-`); `CC` overrides. It is freestanding (`-ffreestanding -fno-builtin -fno-tree-loop-distribute-patterns -fno-stack-protector -fno-asynchronous-unwind-tables`), so it needs no libc or libgcc, and lands in the object path fpc gets with `-Fo`; `sylz.pas` links it with `{$L sylzc.o}`. On 32-bit x86 the decoder's C is compiled twice, for SSE2 (`target("sse2")`; +22-27% decode on Windows 7 32-bit) and for plain i686, and picks one with cpuid on its first call: one binary for any x86. `-DSYLZC_NO_SSE2` (via `CFLAGS_EXTRA`) keeps only the i686 one. The compressors stay i686. `-dSYLZ_PUREPASCAL` builds without it. Rule: C only where Free Pascal's code falls short, never the main language, always next to a Pascal reference.

## Assembler paths

On x86-64, `src/sylz.pas` uses five assembler routines (the decoder's fast loop, the compressor of levels 0–1, the compressor of levels 2–3, the hash-chain search of levels 4–8, the binary tree of levels 9–10) and `src/sylzhuf.pas` two (format v3's Huffman bulk loop, with BMI2's `shrx` when cpuid reports it, and without), for both the SysV (Linux) and Microsoft x64 (Win64) calling conventions. Everywhere else, or with `-dSYLZ_PUREPASCAL`, the Pascal versions run. At run time `SylzUseAsm := False` switches sylz to the Pascal paths (assembler and C), and on x86_64 `SylzPreferC := True` takes the C paths instead of the assembler ones (`sylzbench`: `SYLZ_C=1`; the fuzzer rotates all three) (`sylzbench`: `SYLZ_NOASM=1`), and `HufUseAsm` / `HufUseBmi2` the Huffman decoder (`SYLZ_NOBMI2=1`). Both paths give the same results, and the assembler and Pascal compressors the same bytes.

## Tests

```sh
fpc -O3 -Fusrc -FUout/units -FEout tests/sylzfuzz.pas
out/sylzfuzz 3000 SAMPLE-FILES...
```

Per case: random, small-alphabet, periodic, run-heavy, long-match or real-file input (slices of the sample files), any level, format v2 or v3 at random; roundtrip; compress again with the other code path and compare bytes; the Huffman decoder rotates through Pascal, assembler and assembler with BMI2; decode four corrupted copies and a truncated one, and decode into a buffer one byte short. All buffers sit flush against a `PROT_NONE` guard page, so any out-of-bounds access faults. Linux only.

## Tools

- `out/sylzbench [-l LEVELS] [-t SECONDS] [-ec] FILE...` — in-memory benchmark. `SYLZ_DUMP=prefix` writes each compressed block to `prefix.LEVEL`; `SYLZ_LOAD=prefix` decodes those blocks instead of compressing (decode-only timing; one file per prefix).
- `bench/sylzstats.pas` — literal/match/offset histograms and repeat-offset rates of a dumped block.

## Legacy Rust

The v0.1.x sources are archived in `legacy/rust/syc-rust-v0.1.29.zip`:

```sh
cd legacy/rust
unzip syc-rust-v0.1.29.zip
cargo build --release
cargo +1.77.2 build --release --target i686-pc-windows-gnu   # Windows 7 32-bit
```
