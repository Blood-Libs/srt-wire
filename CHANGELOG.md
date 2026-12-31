# Changelog

All notable changes to `srt_wire` (`Blood-Libs/srt-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Modular Arithmetic & Word-Swapped UTF-8 (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `SrtError` covering all Data, Control, Handshake,
    HaiCrypt Key Material, NAK loss list, UTF-8/NUL string, and writer validation failures.
  - 31-bit modular `SeqNumber` (`seq_truncate`, `seq_add`, `seq_sub`, `seq_diff`, `seq_cmp` with
    antisymmetric antipode tie-break) and 26-bit modular `MsgNumber` arithmetic.
  - Zero-allocation `WordSwappedStrView` decoding and strictly validating 32-bit LE word-swapped
    UTF-8 strings (`SID`, `Congestion`, `Filter`) with embedded-NUL and RFC 3629 UTF-8 rejection.
- **Packet Header & Data Packets (`packet.blood`):**
  - Top-level `parse_packet`, `parse_packet_with_ip_mode`, `is_data_packet`, `is_control_packet`,
    and `PacketView`.
  - Zero-copy `DataPacketView` (`seq_number`, `PacketPosition`, `order_flag`, `KeyFlag`,
    `retransmitted_flag`, `message_number`, `timestamp`, `dest_socket_id`, `payload: [u8]`),
    `DataHeader`, and 16-byte AES-GCM `aad()` derivation (retransmitted bit masked to `0`).
- **Control Packets & Zero-Alloc Streaming Iterators (`control.blood`):**
  - All 10 control types: `Handshake` (`0x0000`), `KeepAlive` (`0x0001`), `Ack` (`0x0002`),
    `Nak` (`0x0003`), `CongestionWarning` (`0x0004`), `Shutdown` (`0x0005`), `AckAck` (`0x0006`),
    `DropReq` (`0x0007`), `PeerError` (`0x0008`), and `UserDefined` (`0x7FFF`).
  - `HandshakeView` (UDTv4 & SRT HSv5, IPv4 LE & IPv6 BE, Induction/Waveahand/Conclusion/Agreement
    and Core/Server/User Rejections) plus zero-allocation `HandshakeExtIter` for `HSREQ`/`HSRSP`
    (`SrtVersion`, `SrtFlags`, `recv_tsbpd_delay`, `send_tsbpd_delay`), HaiCrypt `KMREQ`/`KMRSP`
    (`KeyMaterialView`, `sign = 0x2029`, AES-128/192/256 CTR & GCM), `SID`, `Congestion`, `Filter`,
    `Group`, and unknown future extensions.
  - `AckView` (`Light` 4B, `Small` 16B+, `Full` 16B..28B with optional rate/capacity stats).
  - `NakView` + zero-allocation `NakLossIter` validating and streaming singletons (`bit 31 = 0`)
    and circularly forward inclusive ranges (`bit 31 = 1`) in O(words) DoS-safe time.
- **Canonical Zero-Alloc & Growable Writers (`writer.blood`):**
  - `@derive(Copy)` zero-allocation `SliceSrtWriter` over caller-owned `mut [u8]` and growable
    `SrtWriter` over `std.bytes.Bytes`, serializing all Data and Control packets with automatic
    HSv5 `extension_field` bitmask backpatching — 100% wire-compatible with Haivision `libsrt` and
    Rust `srt-protocol 0.5.1`.
- **Verification Suite (`packet_tests.blood`, `control_tests.blood`, `property_tests.blood`):**
  - 22 VM tests including real Wireshark/Haivision/FFmpeg hex vectors, `@budget(max_heap_allocs: 0)`
    proofs for `parse_packet`, `HandshakeExtIter`, `NakLossIter`, `WordSwappedStrView`, and
    `SliceSrtWriter`, plus `std.Tape` round-trip and zero-trap fuzz tests.
