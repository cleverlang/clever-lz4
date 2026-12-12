# clever-lz4

LZ4 in [Clever](https://github.com/cleverlang/cleverlang): the block format and the frame format (v1.6.4), both
directions, with no `unsafe`, compiled to one C file with a plain C ABI (`clever c`) and
to WebAssembly (`clever wasm --direct`, Clever's verified emitter, or through LLVM).

- **liblz4's bytes.** The fast compressor gives `LZ4_compress_fast_extState`'s blocks at
  every acceleration, LZ4-HC gives `LZ4_compress_HC_extStateHC`'s at every level 3..12,
  and the frame encoder gives `LZ4F_compressFrame`'s frames at every level, block size,
  block mode and option set: byte for byte liblz4 1.11.1, checked on every gate run
  against the library itself (`tests/c/bcheck.c`, `tests/c/fcheck.c`).
- **liblz4's verdicts.** The block decoder accepts and rejects what `LZ4_decompress_safe`
  does, with one deliberate difference: a match of offset 0, which the block format calls
  invalid and liblz4 decodes as zero bytes, is rejected. The frame decoder makes
  `LZ4F_decompress`'s checks in its order, with its error codes. Differential fuzzing
  against liblz4 under ASan/UBSan (1,200,000 runs per full gate, 600,000 per decoder)
  finds no other difference.
- **Total on untrusted input.** All 14 public exports are `@noabort(strict)`: on every
  build the compiler checks that no bounds, overflow, shift, division or unwrap trap site
  is left, and that no export allocates, recurses or calls the host. `tools/sites.py`
  finds 0 trap sites on both C and Wasm, `dist/clever_lz4.c` contains 0 trap lines, and
  `tools/wasm_traps.py` confirms 0 reachable or unreachable trap checks in both
  `dist/clever_lz4.wasm` (`--direct`) and the LLVM Wasm build. Corrupted input, or a
  workspace full of garbage, gives an error value or other bytes, never a crash or an
  access outside the buffers.
- **Proven laws.** 28 laws are proven by the Clever kernel (`proof by bv`): XXH32's
  steps are bijections, the encoders' hash indexes stay in their tables and are
  liblz4's, the skip schedule is liblz4's, `LZ4_compressBound` cannot overflow, the
  decoder's short-sequence copies stay within the room they check, the error encoding
  round-trips.
- **Speed.** Against liblz4 1.11.1 built from source with the same `-O3 -mcpu=native`
  and lz4_flex 0.14.2 (safe and unsafe): BENCHMARKS.md has every row; the summary is
  below.

## Use from C

Copy `dist/clever_lz4.c` and `dist/clever_lz4.h`: one translation unit, no dependencies.

```c
#include "clever_lz4.h"

uint64_t cap = clever_lz4_compress_bound(n);
uint8_t *z = malloc(cap), *ws = malloc(clever_lz4_ws_size_fast());
uint64_t zn = clever_lz4_compress_fast_ws(src, n, z, cap, 1, ws, clever_lz4_ws_size_fast());
if (clever_lz4_is_error(zn)) { /* clever_lz4_error_code(zn): an LZ4F error code */ }

uint64_t r = clever_lz4_decompress_safe(z, zn, out, n);   /* r == n, or an error */
```

| function | liblz4 | what |
|---|---|---|
| `clever_lz4_decompress_safe(src, n, dst, cap)` | `LZ4_decompress_safe` | one block; the decoded size or an error |
| `clever_lz4_compress_bound(n)` | `LZ4_compressBound` | 0 above `LZ4_MAX_INPUT_SIZE` |
| `clever_lz4_ws_size_fast()` | | bytes of the fast compressor's workspace (16 KiB) |
| `clever_lz4_compress_fast_ws(src, n, dst, cap, accel, ws, wn)` | `LZ4_compress_fast_extState` | the same block; no allocation |
| `clever_lz4_ws_size_hc()` | | bytes of the HC workspace (384 KiB) |
| `clever_lz4_compress_hc_ws(src, n, dst, cap, level, ws, wn)` | `LZ4_compress_HC_extStateHC` | levels 3..12 (others clamped) |
| `clever_lz4f_decompress(dst, cap, src, n)` | `LZ4F_decompress` | every frame of the input (skippable frames skipped), one shot |
| `clever_lz4f_content_size(src, n)` | | the first frame's recorded content size (0: none) |
| `clever_lz4f_compress_bound(n, block_size_id, opts)` | `LZ4F_compressFrameBound` | |
| `clever_lz4f_ws_size(level)` | | bytes of the frame encoder's workspace |
| `clever_lz4f_compress_ws(dst, cap, src, n, level, block_size_id, opts, ws, wn)` | `LZ4F_compressFrame` | the same frame; no allocation |
| `clever_lz4_xxh32(src, n, seed)` | `XXH32` | |
| `clever_lz4_is_error(r)`, `clever_lz4_error_code(r)` | `LZ4F_isError`, `LZ4F_getErrorCode` | |

A result is a value or an error encoded as lz4frame.h encodes them (`(size_t)-code`, the
`LZ4F_errorCodes`), so `LZ4F_isError` reads it too. Frame options (`opts`): 1 independent
blocks, 2 block checksums, 4 content checksum, 8 content size; `block_size_id` 4..7 (0:
64 KiB), lowered to the smallest that holds the input, as `LZ4F_compressFrame` does.
Levels below 3 use the fast compressor (level -k: acceleration k + 1), 3..12 LZ4-HC. A
workspace serves one call at a time and may be reused; its contents on entry do not
change the output.

## Use from WebAssembly

`dist/clever_lz4.wasm` (`clever wasm --direct`) exports the same functions and its
memory; a `&Bytes` parameter is an (i32 pointer, i64 length) pair into that memory above
`__heap_base`. `tests/wasm/wcheck.mjs` and `bench/wasm/bench.mjs` show the calls.

## Layout

| path | what |
|---|---|
| `src/block_dec.clvr` | the block decoder: a fast loop of whole sequences with wide copies, a safe loop that applies liblz4's end-of-block rules exactly |
| `src/block_enc.clvr` | the fast compressor (`LZ4_compress_generic`'s search, catch-up, sequences; U16 and U32 tables) |
| `src/hc_enc.clvr` | LZ4-HC: hash chains (levels 3..9, pattern analysis from 9) and the optimal parser (10..12) |
| `src/frame.clvr`, `src/frame_enc.clvr` | frames: decoding with LZ4F's checks; encoding as `LZ4F_compressFrame` |
| `src/xxhash32.clvr` | XXH32 and its laws |
| `src/errors.clvr`, `src/api.clvr` | result encoding; the exports |
| `tests/` | the gate (`tests/run.sh`), the C and wasm checkers, the corpus generator, the unit package and its `clever.lock` |
| `bench/` | the corpus, the C, Rust and wasm harnesses, liblz4 from source, `run.sh`, `report.py`; `bench/results/` the raw logs |
| `tools/` | `clever.sh` (which compiler), `heavy.sh` (the host lock), `prove.sh`, `sites.py` (trap sites), `dist.sh` |
| `dist/` | the drop-in files (regenerated by `tools/dist.sh`, checked by the gate) |

## Build

Install [CleverLang 0.2.3](https://github.com/cleverlang/cleverlang/releases/tag/v0.2.3).
Run the following from the repository root with `clever` on PATH, or set
`CLEVER_BIN` to its absolute path.

```sh
tools/dist.sh out/rebuild
```

This creates a C implementation, its header and a WebAssembly module in
`out/rebuild/`. The [benchmark report](BENCHMARKS.md) and [raw logs](bench/results)
describe the original measured build. Rebuilding with another compiler can
change performance.

To select individual outputs use the commands below.

```sh
tools/clever.sh c src/api.clvr --require-noabort -o clever_lz4.c   # C
tools/clever.sh header src/api.clvr -o clever_lz4.h
tools/clever.sh wasm src/api.clvr --require-noabort --direct -o clever_lz4.wasm  # Wasm 2.0, direct emitter
tools/dist.sh                                                      # dist/: all three
```

`tools/clever.sh` runs `$CLEVER_BIN` if set, else `clever` on `PATH`, else
`../cleverlang/.lake/build/bin/clever`. Everything is built with `CLEVER_TV=strict`
(translation validation of every optimized function; a rejection is an error).

## Tests

`tests/run.sh` (a few minutes once proofs are cached; `--full`: the large corpus and the
long fuzzing runs) needs clang, node, python3, cargo, and Homebrew's liblz4 and `lz4`
CLI (the references; expected outputs never come from the code under test):

1. **Obligations.** Every law proven by the kernel; the exports' `@noabort` obligations
   exactly `tests/noabort.expect`; `--require-noabort`; no trap site left on C or wasm.
2. **XXH32** against the published vectors and a model.
3. **Blocks**, at -O2 and under ASan/UBSan: the fast compressor and LZ4-HC give liblz4's
   bytes at every acceleration and level; every block decodes through Clever, liblz4
   and lz4_flex, exact-size and one byte short.
4. **Frames**: every corpus frame (the `lz4` CLI's at every level and option, and
   hand-built ones: skippable frames, several frames, empty frames, uncompressed blocks,
   a dictionary ID) decodes to its content and fails one byte short, as `LZ4F_decompress`;
   Clever's frames are `LZ4F_compressFrame`'s bytes, decode through LZ4F, lz4_flex and
   Clever, pass `lz4 -t`, and do not depend on the workspace's contents; the C ABI's
   boundary cases.
5. **Differential fuzzing** of both decoders against liblz4 under ASan/UBSan (with
   `--full`, 300,000 mutated inputs per decoder, each at two output capacities: 600,000
   runs each): no wrong verdict, no crash; every input only Clever rejects has an offset
   of 0.
6. **Wasm**: both routes decode the corpus, give the native bytes for every encoder, and
   agree with native Clever on 500,000 fuzzed inputs (`--full`).
7. **dist/** regenerates byte for byte, and `tests/unit/clever.lock` (the package's
   trust surface) is current.

## Responsible disclosure

If differential fuzzing finds an input on which liblz4, lz4_flex or any other reference
crashes or misbehaves, the gate stops (`reference-crash.bin`). Such an input is never
committed: it is kept outside the repository (a private directory, mode 700) and reported
to the project concerned first.

## Benchmarks

Against liblz4 1.11.1 built with the same `-O3 -mcpu=native`, and lz4_flex 0.14.2, on
an M5 Max (BENCHMARKS.md has every row, the method and the raw logs; 15 paired rounds;
a win is more than 5% faster, a loss more than 5% slower):

- **Decompression** has **0 losses** against liblz4 across all 60 rows from 64 KiB to
  16 MiB (`0.961` to `1.506`: **18 wins, 42 ties, 0 losses**; peak **32.4 GB/s** on
  `json-1m` frames and **1.506x** on `json-4m` blocks). Against `lz4_flex` safe it wins
  57 and ties 3 (`0.992` to `2.576`); against `lz4_flex` unsafe it wins 51 and ties 9
  (`0.974` to `2.198`).
- **Compression** matches liblz4's bytes identically: fast block compression ties on 13
  of 15 rows (`0.922` to `1.010`, ahead on `src-64k` and `json-1m`); fast + level-1
  frames total **0 wins, 18 ties, 12 losses**; LZ4-HC + level-9 frames total **3 wins, 4
  ties, 50 losses** (`0.838` to `1.070`, winning `mixed-64k` HC 3, `bin-64k` HC 9, and
  `bin-64k` L9 frames). Against `lz4_flex` safe (zero-copy `Cursor::new` shim): **19
  wins, 6 ties, 5 losses**; against `lz4_flex` unsafe: **4 wins, 17 ties, 9 losses**.
- In all, against liblz4 **21 wins, 64 ties, 62 losses** over 147 rows (down from 98
  losses in Round 1); against `lz4_flex` safe **76 wins, 9 ties, 5 losses**; against
  `lz4_flex` unsafe **55 wins, 26 ties, 9 losses**.
- **WebAssembly** (`node --no-maglev`): `clever wasm --direct` (105 `v128` SIMD128
  instructions, 0 reachable/unreachable traps) is faster than the LLVM route on 4 of 40
  rows (`json-64k` and `mixed-64k` decompression, up to `1.128x`), ties on 4, and trails
  on 32 (`--direct` `json-1m` decompression reaches **16.7 GB/s**, LLVM **22.6 GB/s**).

`bench/run.sh` reproduces the run under the host lock; `bench/report.py` makes the tables.

## License

[Apache 2.0 with LLVM Exceptions](LICENSE). See [NOTICE](NOTICE).
