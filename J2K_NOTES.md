# j2k decoder notes

Persimmon decodes JP2 sources with the pure-Rust [`j2k`](https://github.com/frames-sg/j2k) crate, built against 0.15.1 from crates.io. These notes cover how Persimmon uses it, the measurements behind its memory reservation and early decodes, and the current tile-rendering baseline. Comparisons with Kakadu, which Persimmon used until 2026-10-30, and with earlier j2k releases are in the history of this file.

## Using it

`src/j2k_decoder.rs` memory-maps the source and decodes the requested region. It discards resolution levels for smaller outputs, decodes on one thread per request, and checks the decoded size against `PERSIMMON_MAX_DECODE_PIXELS`. If a codestream has fewer resolution levels than a request wants, it decodes at the lowest available level and the resize does the rest. Grayscale sources decode to one channel. `/metrics` counts these renders as `persimmon_j2k_renders_total`. JPEG XL sources still use `jxl-oxide`.

To try an unreleased j2k, point Cargo at a checkout of the j2k repository. Every j2k crate Persimmon uses has to be patched, or Cargo mixes two copies:

```toml
[patch.crates-io]
j2k = { path = "../j2k/crates/j2k" }
j2k-codec-math = { path = "../j2k/crates/j2k-codec-math" }
j2k-core = { path = "../j2k/crates/j2k-core" }
j2k-native = { path = "../j2k/crates/j2k-native" }
j2k-profile = { path = "../j2k/crates/j2k-profile" }
j2k-types = { path = "../j2k/crates/j2k-types" }
```

## Memory reservation

Persimmon reserves extra `PERSIMMON_MAX_TEMP_BITMAP_BYTES` for each j2k decode: 4 bytes per sample of the region j2k decodes, after discarding resolution levels, plus 4 MiB. That is on top of the 12 bytes per region pixel that every JP2 request reserves.

With j2k 0.13.1, measured on 2026-10-29 with a counting allocator around `j2k_decoder::decode_region`, over every 1024 px tile at every scale of `archival.jp2`, `large-plt.jp2`, `large.jp2` and a grayscale encoding of `archival.jp2` (654 tiles):

| Source | Tiles of 256² samples or more | Most above 3 bytes per sample | Largest peak |
| --- | ---: | ---: | ---: |
| 6000 × 4000 RGB, PLT | 2.0 to 2.6 bytes per sample | none | 6.9 MiB |
| 18000 × 12000 RGB, PLT | 2.1 to 6.2 bytes per sample | 0.9 MiB | 7.4 MiB |
| 18000 × 12000 RGB, no PLT | 2.0 to 5.0 bytes per sample | 1.9 MiB | 9.0 MiB |
| 6000 × 4000 gray | 1.9 to 2.7 bytes per sample | none | 2.6 MiB |

Peaks include the output buffer. The tiles above 3 bytes per sample are small reduced-resolution tiles of the 18000 × 12000 images, where a roughly fixed cost is spread over few samples. Every tile peaked at least 3.3 MiB below its reservation. A full 1024 px RGB tile reserves about 28 MiB: 12 MiB for the request and 16 MiB for j2k.

## Decoding before the source has downloaded (2026-11-24)

`src/j2k_index.rs` finds where each resolution's packets end in a JP2 with one RPCL tile-part and PLT markers; see [Source downloads](Configuring.md#source-downloads). j2k 0.14.0 reads every tile-part header and the EOC marker, so those bytes must be on disk too. Given only the main header, the tile-part header, the packets up to the cutoff for a reduction level, and the bytes from EOC to the end, a decode at that level is identical to one from the whole file. That held at every level of every SDR JP2 with PLT markers checked locally:

| Source | Size | 1/32 | 1/16 | 1/8 | 1/4 | 1/2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `mg777qb7897_00_0050.jp2`, 5100 × 7377 | 7 MB | 1.6% | 3.7% | 10.4% | 30.3% | 72.9% |
| `large-plt.jp2`, 18000 × 12000 | 48 MB | 1.9% | 5.3% | 14.1% | 32.3% | 64.6% |
| `sdr-map.jp2`, 18000 × 12000 | 214 MB | 0.4% | 1.1% | 3.6% | 11.8% | 38.7% |
| `kp368nb7707_0001.jp2`, 4096 × 252840 | 1,216 MB | 0.4% | 1.0% | 2.9% | 10.1% | |

Percentages are the share of the file a decode at that scale needs, besides the last few bytes. Bytes missing from a source without PLT markers can decode to wrong pixels with no error, so Persimmon never relies on j2k reporting missing data. Sources without PLT markers wait for the whole file until j2k can report where a resolution ends.

With Moto behind a proxy that sent responses at 50 MB/s, the first 1/32-scale image of a source not yet cached took:

| Source | Before | After |
| --- | ---: | ---: |
| `sdr-map.jp2` (214 MB) | 4.5 s | 0.18 s |
| `kp368nb7707_0001.jp2` (1.2 GB) | 25.0 s | 1.3 s |
| `large.jp2` (48 MB, no PLT) | 1.06 s | 1.08 s |

About 1 s of the 1.3 s is Moto, which took 0.25 to 0.46 s to answer each ranged GET of the 1.2 GB object; Persimmon makes two. A full-resolution tile requested next still waited for the rest of the download.

## j2k 0.15.0 against 0.14.0 (2026-12-07)

`tile_bench`, built once against each version, rendered every 1024 px tile at every scale, three rounds per run, natively on an Apple M3 Pro, with peak memory from `/usr/bin/time -l`. Each case ran twice per version, alternating which version went first. The figures are means of those runs, and the footprints are typical values:

| Source | Concurrency | 0.14.0 tiles/s | 0.15.0 tiles/s | 0.14.0 footprint | 0.15.0 footprint |
| --- | ---: | ---: | ---: | ---: | ---: |
| `gg891fv3841_0002.jp2`, 5661 × 8287 SDR | 1 | 8.4 | 8.5 | 57 MiB | 57 MiB |
| | 8 | 52.8 | 53.0 | 199 MiB | 199 MiB |
| `archival.jp2`, 6000 × 4000, PLT | 1 | 18.8 | 19.0 | 18 MiB | 18 MiB |
| | 8 | 123.8 | 124.7 | 74 MiB | 76 MiB |
| 6000 × 4000 gray | 1 | 17.2 | 17.2 | 6 MiB | 6 MiB |
| | 8 | 112.4 | 109.9 | 42 MiB | 42 MiB |
| `large-plt.jp2`, 18000 × 12000, PLT | 1 | 10.1 | 9.9 | 26 MiB | 26 MiB |
| | 8 | 67.3 | 67.6 | 93 MiB | 94 MiB |
| `large.jp2`, 18000 × 12000, no PLT | 1 | 9.0 | 9.0 | 26 MiB | 26 MiB |
| | 8 | 59.2 | 58.4 | 134 MiB | 134 MiB |
| `sdr-map.jp2`, 18000 × 12000, 214 MB | 1 | 5.2 | 5.2 | 24 MiB | 25 MiB |
| | 8 | 34.8 | 34.7 | 96 MiB | 96 MiB |

Every difference is within the spread between runs of the same version. `large.jp2` at concurrency 8 ran five times per version, because the first two 0.15.0 runs were 2 to 4% slower; across all five, the versions overlapped (58.2 to 60.1 tiles/s against 56.4 to 59.6). One 0.15.0 run of the SDR image at concurrency 1 peaked at 79 MiB, and seven others peaked at 57 MiB. The gray source is `gray.j2c` wrapped in a JP2 container. 0.15.0's change to fuse the last IDWT level of grayscale decodes into sample packing didn't change the speed or memory of these tiles.

## j2k 0.15.1 against 0.15.0 (2026-12-26)

0.15.1 rewrites the decoding engine. `tile_bench`, built once against each version, rendered every 1024 px tile at every scale natively on an Apple M3 Pro, with peak memory from `/usr/bin/time -l`. Each case ran twice per version, alternating which version went first. The figures are means of those runs:

| Source | Concurrency | 0.15.0 tiles/s | 0.15.1 tiles/s | 0.15.0 footprint | 0.15.1 footprint |
| --- | ---: | ---: | ---: | ---: | ---: |
| `archival.jp2`, 6000 × 4000, PLT | 1 | 18.6 | 27.4 | 18 MiB | 14 MiB |
| | 8 | 122.9 | 178.0 | 80 MiB | 68 MiB |
| `gg891fv3841_0002.jp2`, 5661 × 8287 SDR | 1 | 8.4 | 11.7 | 57 MiB | 52 MiB |
| | 8 | 53.4 | 73.3 | 200 MiB | 182 MiB |
| `large-plt.jp2`, 18000 × 12000, PLT | 8 | 65.4 | 97.6 | 89 MiB | 86 MiB |
| `large.jp2`, 18000 × 12000, no PLT | 8 | 56.3 | 80.7 | 126 MiB | 223 MiB |
| `sdr-map.jp2`, 18000 × 12000, 214 MB | 8 | 33.7 | 49.4 | 92 MiB | 90 MiB |

Throughput rose 37 to 49%, and repeat runs of a version agreed within about 4%. The laptop was on battery with other applications open.

The footprint of `large.jp2`, which has no PLT markers, grew by about 80% at concurrency 8, and from 69 MiB to 126 and 140 MiB at concurrency 4. A counting allocator around `j2k_decoder::decode_region` found no matching growth in live memory: the largest peak of a single decode was 8.9 MiB with 0.15.0 and 8.6 MiB with 0.15.1. The allocator may be keeping freed memory, but that isn't confirmed, and Linux hasn't been measured.

With the same allocator, every tile of `archival.jp2`, `gg891fv3841_0002.jp2`, `large.jp2`, `large-plt.jp2` and the validator fixture (700 tiles) peaked at least 2.2 MiB below its j2k [memory reservation](#memory-reservation), and decoded to the same pixels with both versions. `sdr-map.jp2` and grayscale sources weren't compared.

## Running the benchmark

```sh
cargo run --release --example tile_bench -- \
  --jp2 image.jp2 --tile 1024 --concurrency 8 --rounds 3
```

Wrap a run in `/usr/bin/time -v` (Linux) or `/usr/bin/time -l` (macOS) to get peak memory.

## Faster decoding

- **Tiled sources.** Re-encoding with `Stiles={1024,1024}` (or matching the advertised tile size) made j2k 0.12.0 much faster on full-resolution tiles. Later releases no longer allocate for the whole tile, so the gain is likely smaller, and it means re-encoding the existing collection.
- **HTJ2K.** j2k's block decoder is much faster for HTJ2K than for classic JPEG 2000. It too would need re-encoding.
- **PLT markers.** Since [#190](https://github.com/frames-sg/j2k/issues/190) (in 0.13.0), sources without PLT markers cost about as much per decode as sources with them, so they aren't needed for memory. They are still needed to [decode before the source has downloaded](#decoding-before-the-source-has-downloaded-2026-11-24).
