# NOTICE

`mcap_robotics` (`Blood-Libs/mcap-robotics`) is an independent, clean-room pure Blood
implementation of the Foxglove MCAP v0 robotics / ROS2 / autonomous sensor-log container
codec, featuring zero-allocation streaming views, IEEE CRC-32 slicing-by-4 validation,
a pure Blood LZ4 Frame v1.6.1 chunk decoder, and a canonical round-trip writer.

## Upstream Reference Studied

- **Project:** `foxglove/mcap` (Rust crate `mcap` `0.26.0`)
  - **Repository:** <https://github.com/foxglove/mcap>
  - **Crate VCS commit SHA (`mcap 0.26.0`):** `968de1453db8a5a39c538dfac5a2a81455dd050f` (`rust/mcap`)
  - **Repository HEAD studied:** `d17c595637fc9ce4ceb965904c59d5a222723e5f`
  - **Original Authors:** Foxglove Technologies Inc. and MCAP contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **Foxglove MCAP File Format Specification v0** (<https://mcap.dev/spec>) — 8-byte leading and
  trailing magic (`\x89MCAP0\r\n`), `(opcode: u8, length: u64 LE, body)` record framing, IEEE 802.3
  CRC-32 (`data_section_crc`, `uncompressed_crc`, `summary_crc`, `Attachment.crc`), all 15 official
  record opcodes (`Header 0x01` through `DataEnd 0x0F`) plus private/extension opcodes (`0x80..=0xFF`),
  grouped Summary and SummaryOffset layout, and O(1) Footer/Index random access.
- **LZ4 Frame Format Specification v1.6.1** (magic `0x184D2204`, skippable frames, independent &
  dependent blocks, optional content size / block checksum / content checksum via XXHash32) for
  pure-Blood `"lz4"` chunk decompression.
- **RFC 3629 UTF-8** strict validation for all MCAP string fields and map keys/values.

This repository contains no code copied verbatim from any upstream Rust, Go, C++, Python, or
TypeScript implementation; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
