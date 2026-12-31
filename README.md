# mcap_robotics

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
