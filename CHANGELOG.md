# Changelog

All notable changes to `mcap_robotics` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Framing & Error Model (`error.blood`):** 8-byte Foxglove MCAP v0 leading/trailing magic
  (`\x89MCAP0\r\n`), `(opcode: u8, len: u64 LE, body)` record framing, constants for all 15
  official opcodes (`0x01..=0x0F`) and private range (`0x80..=0xFF`), `@derive(Copy, Eq, Show)`
  `McapError`, checked unsigned arithmetic, and strict RFC 3629 UTF-8 validation.
- **IEEE CRC-32 Slicing-by-4 (`crc.blood`):** 4×256 compile-time tables with 8-byte unrolled
  little-endian word loads (`crc32_ieee`, `crc32_ieee_update`, streaming `Crc32Hasher`) for
  `data_section_crc`, `uncompressed_crc`, `summary_crc`, and `Attachment.crc`.
- **All 15 Official Record Views (`records.blood`):** Zero-allocation `@derive(Copy)` parsers and
  structs for `Header`, `Footer`, `Schema`, `Channel`, `Message`, `Chunk`, `MessageIndex`,
  `ChunkIndex`, `Attachment`, `AttachmentIndex`, `Statistics`, `Metadata`, `MetadataIndex`,
  `SummaryOffset`, `DataEnd`, and `Unknown`/private records, plus zero-allocation iterators
  (`MapEntryIter`, `MessageIndexIter`, `ChannelOffsetIter`, `ChannelCountIter`).
- **Zero-Allocation Streaming Reader (`reader.blood`):** O(1) `McapView.parse`, `RawRecordIter`,
  `SummaryView` with `SummaryView.validate()` and typed iterators, stack-allocated O(1)
  `ChannelTopicCache`, `MessageIter` (direct + uncompressed `""` chunks with optional chunk CRC-32
  verification), and O(1) random-access `read_chunk_at`, `read_message_index_at`,
  `read_attachment_at`, `read_metadata_at`, and `seek_message`.
- **Pure Blood LZ4 Frame v1.6.1 Decoder (`lz4.blood`):** XXHash32 + LZ4 Frame decoder supporting
  independent/dependent blocks, uncompressed blocks, skippable frames, optional content/block
  checksums, and explicit `max_out` anti-zip-bomb caps (`lz4_decompress_frame`,
  `decompress_chunk_records`).
- **Canonical Writer (`writer.blood`):** `McapWriter` with chunked and unchunked modes, schema
  and channel deduplication, lexicographically sorted metadata maps, `MessageIndex` generation,
  `Attachment` / `Metadata` / private records, `DataEnd`, grouped `Summary`, `SummaryOffset`,
  and `Footer` CRCs fully readable by Foxglove `mcap 0.26.0`.
- **Verification Suite (`mcap_tests.blood`, `property_tests.blood`):** 20 Blood BIR VM tests
  including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip properties, and zero-trap
  arbitrary/mutated-byte fuzzing.
