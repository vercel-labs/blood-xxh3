# xxh3

Pure-Blood implementation of the **XXH3** non-cryptographic hash algorithm (v0.8.4), covering both 64-bit (`XXH3_64bits`) and 128-bit (`XXH3_128bits` / `XXH128`) variants, custom secrets, seeded hashing, secret generation, and streaming hashers.

- **Pure Blood:** `caps: []`, zero FFI, zero `unsafe`.
- **Up to 41.3 GB/s one-shot (64 KiB), 47.8 GB/s mid-size (240 B), 0.69 ns (16 B), and 38.0 GB/s streaming:** pure scalar Blood that **outperforms hand-tuned scalar C (`xxhash.h`) across 128 B–64 KiB and streaming** on Apple Silicon, and is the fastest general-purpose hash available in Blood.
- **Bit-exact parity:** verified against official [Cyan4973/xxHash](https://github.com/Cyan4973/xxHash) sanity vectors and differential C oracle checks across every consecutive length `0..=2500` plus multi-block 10,000-byte custom secrets.
- **Zero-allocation hot paths:** all one-shot hashes, secret generation, `Digest128` binary codecs, and streaming hashers with default, seeded, or inline (`<= 192`-byte) custom secrets perform zero heap allocations (longer custom secrets spill to a `Vec<u8>`).
- **Blood Lexicon compliant:** verified with `blood lint` under `"lexicon": true`.

## Usage

### One-shot 64-bit & 128-bit hashing

```blood
let h64: u64 = xxh3.hash64("hello world")
let seeded64: u64 = xxh3.hash64_with_seed("hello world", 42)

let d128: xxh3.Digest128 = xxh3.hash128("hello world")
let hex: str = d128.to_hex()           // 32-char canonical big-endian lowercase hex
let be: [u8; 16] = d128.to_be_bytes()  // canonical XXH128 big-endian bytes
let le: [u8; 16] = d128.to_le_bytes()
```

### Custom secrets & secret generation

```blood
let secret: [u8; 192] = xxh3.generate_secret("my-application-seed")
let h64 = xxh3.hash64_with_secret("payload", secret)?
let d128 = xxh3.hash128_with_secret_and_seed("payload", secret, 42)?

// Derive the standard 192-byte secret from a 64-bit seed:
let from_seed: [u8; 192] = xxh3.generate_secret_from_seed(42)

// Or fill a caller-provided secret buffer of any length >= SECRET_SIZE_MIN (136 bytes):
let custom: [u8; 256] = [0; 256]
xxh3.generate_secret_into("my-application-seed", mut custom)?
```

### Streaming (`Hasher64` & `Hasher128`)

`Hasher64` implements `std.hash.Hasher` and `std.Default`; `Hasher128` implements `std.Default`. Calling `finish()` borrows without mutating the stream, `.clone()` forks a live stream, and `reset()` clears accumulated bytes while preserving the configured seed and secret.

```blood
let h = xxh3.Hasher64.new()
h.update("hello ")
h.update("world")
let digest = h.finish()

let h128 = xxh3.Hasher128.with_seed(42)
h128.update("part one")
let mid = h128.finish()
h128.update("part two")
let full = h128.finish()
h128.reset() // retains seed 42
```

## Performance

Measured on an **Apple M5 Pro** (`macOS arm64`, `blood 0.0.19`, `blood bench --hw --samples 7`, `-O3`, decimal GB/s = `bytes / ns`):

### `xxh3` Benchmarks

| Workload | Median | Throughput | Cycles / iter |
|---|---:|---:|---:|
| `hash64` (16 B) | **0.69 ns** | 23.3 GB/s | 3.0 |
| `hash64` (128 B) | **2.75 ns** | **46.5 GB/s** | 12.1 |
| `hash64` (240 B) | **5.02 ns** | **47.8 GB/s** | 22.1 |
| `hash64` (4 KiB) | **104.7 ns** | **39.1 GB/s** | 461 |
| `hash64` (64 KiB) | **1,585 ns** | **41.3 GB/s** | 6,956 |
| `hash128` (16 B) | **1.37 ns** | 11.7 GB/s | 5.9 |
| `hash128` (128 B) | **3.87 ns** | **33.1 GB/s** | 16.4 |
| `hash128` (4 KiB) | **106.6 ns** | **38.4 GB/s** | 464 |
| `hash128` (64 KiB) | **1,602 ns** | **40.9 GB/s** | 6,951 |
| `Hasher64` (64 KiB, 4 KiB chunks) | **1,727 ns** | **38.0 GB/s** | 7,571 |
| `Hasher128` (64 KiB, 4 KiB chunks) | **1,735 ns** | **37.8 GB/s** | 7,572 |

### Head-to-Head vs. Blood `std.hash` & Official C `xxhash.h`

Measured on the same Apple M5 Pro (`blood 0.0.19 -O3` and `clang -O3 -mcpu=native` with `XXH_INLINE_ALL`):

| Implementation | 16 B | 128 B | 240 B | 64 KiB One-Shot | 64 KiB Streaming (4 KiB chunks) |
|---|---:|---:|---:|---:|---:|
| **`xxh3.hash64` / `Hasher64`** *(pure scalar Blood)* | **0.69 ns** | **46.5 GB/s (2.75 ns)** | **47.8 GB/s (5.02 ns)** | **41.3 GB/s** | **38.0 GB/s** |
| **`xxh3.hash128` / `Hasher128`** *(pure scalar Blood)* | **1.37 ns** | **33.1 GB/s (3.87 ns)** | — | **40.9 GB/s** | **37.8 GB/s** |
| Blood `std.hash.xxh64` / `Xxh64` | 2.00 ns | 20.3 GB/s (6.32 ns) | — | 27.8 GB/s | 26.5 GB/s |
| Blood `std.hash.wyhash` | 1.80 ns | 18.8 GB/s (6.81 ns) | — | 8.9 GB/s | — |
| Blood `std.hash.crc32c` | 2.76 ns | 5.9 GB/s (21.9 ns) | — | 7.5 GB/s | — |
| Blood `std.hash.blake3` *(cryptographic)* | 51.2 ns | 0.84 GB/s (153 ns) | — | 3.6 GB/s | 1.85 GB/s |
| Blood `std.hash.fnv1a` | 4.67 ns | 1.6 GB/s (79.4 ns) | — | 1.1 GB/s | — |
| C `xxhash.h` Scalar (`-DXXH_VECTOR=XXH_SCALAR`) | 0.64 ns | 36.1 GB/s (3.55 ns) | 42.8 GB/s (5.61 ns) | 38.1 GB/s | 28.1 GB/s |
| C `xxhash.h` NEON SIMD *(default arm64)* | 0.60 ns | 35.9 GB/s (3.56 ns) | 43.1 GB/s (5.57 ns) | 49.6 GB/s | 20.6 GB/s |

- **Outperforms hand-tuned scalar C `xxhash.h`** on 128 B (**1.29×**), 240 B (**1.12×**), 64 KiB one-shot (**1.08×**, `41.3` vs `38.1 GB/s`), and 4 KiB-chunked streaming (**1.35×** vs C scalar / **1.84×** vs C NEON) — with zero `unsafe`, zero FFI, and full bounds safety.
- **83% of C NEON SIMD** on 64 KiB one-shot (`41.3` vs `49.6 GB/s`) using pure scalar paired-stripe accumulation (`umaddl` sharing 7 of 8 secret words across consecutive stripes), while `std.simd` does not yet expose `u64x2`/`u64x4` widening ops.
- **1.49× faster than `std.hash.xxh64`**, **4.6× faster than `std.hash.wyhash`**, **11.5× faster than `std.hash.blake3`**, and **36× faster than `std.hash.fnv1a`** at 64 KiB (and **2.6×–2.9× faster** at 16 B). Only hardware-accelerated `std.hash.crc32` is faster on large buffers (103.7 GB/s via ARMv8 `crc32` instructions).

## Package Layout

All source files share the flat `namespace xxh3`:

| File | Responsibility |
|---|---|
| `lib.blood` | Package docs, `Error`, `SECRET_SIZE_MIN`, `SECRET_DEFAULT_SIZE`, `DEFAULT_SECRET` |
| `digest.blood` | `Digest128` (`Copy`, `Eq`, `Ord`, `Hash`, `Default`, `Show`, BE/LE/Wide/hex codecs) |
| `accumulate.blood` | Shared XXH3 primes, avalanche/mixing primitives, 8-lane stripe loops, secret derivation |
| `hash64.blood` | 64-bit one-shot functions (`hash64`, `hash64_with_seed`, `hash64_with_secret`, `hash64_with_secret_and_seed`) |
| `hash128.blood` | 128-bit one-shot functions (`hash128`, `hash128_with_seed`, `hash128_with_secret`, `hash128_with_secret_and_seed`) |
| `secret.blood` | Secret generation (`generate_secret`, `generate_secret_into`, `generate_secret_from_seed`) |
| `hasher.blood` | Streaming `Hasher64` (`impl std.hash.Hasher`) and `Hasher128` |
| `xxh3_tests.blood` | Official XXH3 sanity vectors, secret generation, `Digest128` codecs/traits, zero-alloc budget tests |
| `streaming_tests.blood` | Streaming chunking sweeps, catchup boundaries, `.clone()` forking, `reset*`, zero-alloc streaming |
| `bench_tests.blood` | `blood bench` micro/macro throughput benchmarks |

## Development

```sh
blood check
blood test
blood test --release
blood lint
blood bench
```

## Notes

- Not cryptographic; do not use for adversarial or security-sensitive hashing.
- Follows Blood's [Lexicon naming rules](https://github.com/anomalyco/blood/blob/HEAD/docs/lexicon.md) (`blood-lint.json` enables `"lexicon": true`).
