# mcap_robotics

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mcap-robotics/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mcap-robotics/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mcap-robotics@v0.1.0 --name mcap_robotics`
> **Docs & Benchmarks:** [blood-libs.github.io/mcap-robotics/](https://blood-libs.github.io/mcap-robotics/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.273 ms | 0.247 ms | Rust 1.11× faster |
| WASM32 `Oz` gz | 9.4 KiB | 58.6 KiB | -84% |
| Native ELF / RSS | 158.5 KiB / 1880 KiB | 410.2 KiB / 2180 KiB | -61% ELF |
| LLVM Tests | 20/20 passed (1.00s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) zero-allocation binary codec for **Foxglove MCAP v0** robotics, ROS2, and
autonomous sensor-log containers (`application/vnd.mcap`).

- **Pure & Portable:** `caps: []`, `0 unsafe`, `0 extern service`, zero I/O, zero external
  dependencies — compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-Allocation Streaming Reader (`@budget(max_heap_allocs: 0)`):** `McapView`, `RawRecordIter`,
  `SummaryView`, `MessageIter`, `ChannelTopicCache`, `MapEntryIter`, `MessageIndexIter`,
  `ChannelOffsetIter`, and `ChannelCountIter` are all `@derive(Copy)` and perform **0 heap
  allocations** on both valid and error paths.
- **All 15 Official Record Opcodes (`0x01..=0x0F`) + Private Records (`0x80..=0xFF`):**
  `Header`, `Footer`, `Schema`, `Channel`, `Message`, `Chunk`, `MessageIndex`, `ChunkIndex`,
  `Attachment`, `AttachmentIndex`, `Statistics`, `Metadata`, `MetadataIndex`, `SummaryOffset`,
  and `DataEnd`.
- **IEEE CRC-32 Slicing-by-4 (`crc.blood`):** High-throughput 4×256-table slicing-by-4 with
  8-byte unrolled little-endian loads covering `data_section_crc`, `Chunk.uncompressed_crc`,
  `Footer.summary_crc`, and `Attachment.crc`.
- **Chunk Compression:** Mandatory MCAP v0 uncompressed (`""`) chunks decode with **0 heap
  allocations** directly inside `MessageIter` and `McapView.seek_message`. Pure Blood
  **LZ4 Frame v1.6.1** (`"lz4"`, with XXHash32 header/block/content checksums and anti-zip-bomb
  `max_out` bounds) is supported via `decompress_chunk_records` / `lz4_decompress_frame`.
  `"zstd"` and `"zlib"` chunks are classified cleanly via `CompressionKind` and return
  `McapError.UnsupportedCompression` so callers can plug in external decompressors.
- **Canonical Writer (`McapWriter`):** Produces complete, spec-compliant MCAP v0 files (`Header`,
  deduplicated `Schema`/`Channel` with canonically sorted metadata maps, auto-flushing or manual
  `Chunk` + `MessageIndex`, `Attachment`, `Metadata`, `DataEnd`, grouped `Summary`,
  `SummaryOffset`, `Footer`, and trailing magic) **100% readable by Foxglove `mcap 0.26.0`**.

## Modules

| File | Responsibility |
|---|---|
| `error.blood` | MCAP v0 framing constants, 15 opcodes, `@derive(Copy, Eq, Show)` `McapError`, RFC 3629 UTF-8 validator, checked binary readers |
| `crc.blood` | IEEE 802.3 CRC-32 slicing-by-4 (`crc32_ieee`, `crc32_ieee_update`, streaming `Crc32Hasher`) |
| `records.blood` | All 15 `@derive(Copy)` record structs, `Record` enum, `parse_record`, zero-alloc map/index iterators |
| `lz4.blood` | Pure Blood XXHash32 + LZ4 Frame v1.6.1 decoder (`lz4_decompress_frame`, `decompress_chunk_records`) |
| `reader.blood` | Zero-alloc `McapView`, `RawRecordIter`, `SummaryView`, `MessageIter`, `ChannelTopicCache`, O(1) random-access seeks |
| `writer.blood` | Canonical chunked & unchunked `McapWriter` producing `mcap 0.26.0`-compatible containers |
| `mcap_tests.blood` | Unit test suite covering all 15 opcodes, CRCs, UTF-8, round-trips, LZ4 frames, and corruption/overflow guards |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip properties, and zero-trap fuzzing |

## Quick Example

```blood
// Write a canonical chunked ROS2 MCAP v0 recording
let w: mcap_robotics.McapWriter = mcap_robotics.McapWriter.new("ros2", mcap_robotics.DEFAULT_LIBRARY)?
let sid: u16 = w.add_schema("sensor_msgs/msg/Imu", "ros2msg", "float64[3] gyro\n")?
let cid: u16 = w.add_channel(sid, "/camera/imu", "cdr", [
    mcap_robotics.KvPair { key: "frame_id", value: "imu_link" },
])?
w.write_message(cid, 1u32, 1_700_000_000_000u64, 1_700_000_000_500u64, [1u8, 2u8, 3u8, 4u8])?
let raw: Vec<u8> = w.finish()?

// Zero-allocation O(1) parse, CRC validation, Summary inspection, and streaming messages
let view: mcap_robotics.McapView = mcap_robotics.McapView.parse(raw.view_of())?
view.verify_data_crc()?
view.verify_summary_crc()?
if view.summary() is .Some(sv) {
    let cache: mcap_robotics.ChannelTopicCache = mcap_robotics.ChannelTopicCache.from_summary(sv)?
    let mit: mcap_robotics.MessageIter = view.messages_checked()
    loop {
        let .Some(msg) = mit.next()? else { break }
        let topic: Option<[u8]> = cache.topic(msg.channel_id)?
        let _ = topic
    }
}
```

## Verification Gates

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mcap` 0.26.0 + `enumset` 1.0.11 using identical fixtures, identical FNV-1a 64-bit output checksums (`2103340289359018158`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 181-mcap-robotics Benchmark Workload (Foxglove MCAP v0 Robotics / ROS2 Sensor-Log Container)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.273 ms/call | 0.247 ms/call | Rust 1.11× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2180 KiB | -14% |
| **Native ELF binary** (stripped release) | 158.5 KiB | 410.2 KiB | -61% |
| **Release build time** (cold) | 1.6s | 14.0s | 8.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.288 ms/call | 0.374 ms/call | **Blood 1.30× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 17.5 KiB / **9.6 KiB** | 139.3 KiB / 61.2 KiB | -84% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.2 KiB / **9.4 KiB** | 118.2 KiB / 58.6 KiB | -84% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=20 executed=20 passed=20 failed=0 skipped=0 refused=0` (1.00s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.11×** natively (`0.273 ms` vs `0.247 ms`) and **Blood is 1.30× faster in WASM32** (-84% `Oz` gz), with `0 unsafe`, `caps: []`, -61% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
