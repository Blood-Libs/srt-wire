# `srt_wire` — Pure Blood Zero-Alloc Haivision SRT v1.5 & UDTv4 Binary Wire Protocol Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/srt-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/srt-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/srt-wire@v0.1.0 --name srt_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/srt-wire/](https://blood-libs.github.io/srt-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.185 ms | 0.202 ms | **Blood 1.09× faster** |
| WASM32 `Oz` gz | 4.5 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 150.6 KiB / 1848 KiB | 354.6 KiB / 2136 KiB | -58% ELF |
| LLVM Tests | 22/22 passed (1.57s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary wire codec for **Haivision SRT (Secure Reliable Transport v1.5)**
and **UDTv4** (`draft-gg-udt-03`, `draft-sharabayko-srt-01`) in pure **Blood `v0.0.26`**, inspired by
`russelltg/srt-rs` (`srt-protocol 0.5.1`).

## Protocol Coverage

- **Common 16-Byte Header & Data Packets (`packet.blood`):**
  - Bit-31 `F` discriminator (`0` = Data, `1` = Control), `parse_packet`, `parse_packet_with_ip_mode`.
  - Zero-copy `DataPacketView`: 31-bit `seq_number`, 2-bit `PacketPosition` (`Middle`/`Last`/`First`/`Single`),
    `order_flag`, 2-bit `KeyFlag` (`Unencrypted`/`Even`/`Odd`; rejects reserved `0b11`),
    `retransmitted_flag`, 26-bit `message_number`, 32-bit µs `timestamp`, `dest_socket_id`,
    zero-copy `payload: [u8]`, and 16-byte AES-GCM `aad()` derivation.
- **All 10 Control Packet Types (`control.blood`):**
  - **`Handshake` (`0x0000`):** UDTv4 (`Stream`/`Datagram`) & SRT HSv5 (`Induction`, `Waveahand`,
    `Conclusion`, `Agreement`, Core `1000..2000` / Server `2000..3000` / User `>= 3000` rejections),
    IPv4 little-endian & IPv6 big-endian `PeerIp`, plus zero-allocation **`HandshakeExtIter`**:
    - `HSREQ` (`1`) / `HSRSP` (`2`): `SrtVersion`, `SrtFlags` (`TSBPDSND`, `TSBPDRCV`, `CRYPT`,
      `TLPKTDROP`, `PERIODICNAK`, `REXMITFLG`, `STREAM`, `PACKET_FILTER`, `SECDIST`),
      `recv_tsbpd_delay`, `send_tsbpd_delay`.
    - `KMREQ` (`3`) / `KMRSP` (`4`): HaiCrypt `KeyMaterialView` (`version = 1`, `sign = 0x2029`,
      `kk` Even/Odd/Both, `ke_ki`, `CipherType` CTR/GCM/ECB/CBC, `AuthType` pairing check,
      `SE = SRT`, AES-128/192/256, zero-copy `salt` & `wrapped_key`).
    - `SID` (`5`), `Congestion` (`6`), `Filter` (`7`): zero-alloc **`WordSwappedStrView`** (32-bit
      LE word-swapped UTF-8 with strict NUL & RFC 3629 UTF-8 validation).
    - `Group` (`8`), `Reject` (`0`), and forward-compatible `Unknown` skipping.
  - **`KeepAlive` (`0x0001`)**, **`CongestionWarning` (`0x0004`)**, **`Shutdown` (`0x0005`)**, **`PeerError` (`0x0008`)**.
  - **`Ack` (`0x0002`):** `Light` (4B), `Small` (16B+), and `Full` (16B..28B with optional
    `packets_receiving_rate`, `estimated_link_capacity`, `receiving_rate`).
  - **`Nak` (`0x0003`):** DoS-safe O(words) validated `NakView` + zero-allocation **`NakLossIter`**
    yielding `Single { seq }` (`bit 31 = 0`) and circularly forward `Range { start, end }` (`bit 31 = 1`).
  - **`AckAck` (`0x0006`):** non-zero `ack_number` validation.
  - **`DropReq` (`0x0007`):** 26-bit `msg_id` + inclusive `[first_seq..=last_seq]`.
  - **`UserDefined` (`0x7FFF`):** standalone SRT custom control packets (key refresh `KMREQ`/`KMRSP`,
    `HSREQ`/`HSRSP`, `SID`, `Congestion`, `Filter`, `Group`, `Reject`).
- **Canonical Writers (`writer.blood`):**
  - `@derive(Copy)` zero-allocation **`SliceSrtWriter`** over caller-owned `mut [u8]`.
  - Growable **`SrtWriter`** over `std.bytes.Bytes`.
  - Both support streaming HSv5 handshakes (`begin_handshake_v5` → `write_ext_*` → `end_handshake_v5`)
    with automatic `HS_EXT_FLAG_*` bitmask backpatching — 100% wire-compatible with Haivision
    `libsrt` and Rust `srt-protocol 0.5.1`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `parse_packet`, `HandshakeExtIter`, `NakLossIter`,
  `WordSwappedStrView`, and `SliceSrtWriter` all perform **0 heap allocations**, verified by
  `@budget(max_heap_allocs: 0)` unit tests and across a 1,000-packet 251 KiB live broadcast capture
  in the Blood BIR VM.

## Installation

Add `srt_wire` to your `package.blood`:

```blood
Package {
    name: "my_srt_ingest"
    src: "."
    deps: [
        Dep { name: "srt_wire", git: "https://github.com/Blood-Libs/srt-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Packet Parsing & Extension Streaming

```blood
let pkt: srt_wire.PacketView = srt_wire.parse_packet(datagram)?
match pkt {
    .Data(d) => {
        let aad: [u8; 16] = d.aad()
        let _ = (d.seq_number, d.position, d.key_flag, d.payload.len(), aad[4u64])
    }
    .Control(c) => match c.body {
        .Handshake(hs) => {
            let it: srt_wire.HandshakeExtIter = hs.extensions()
            loop {
                let .Some(ext) = it.next()? else { break }
                match ext {
                    .HsReq(h) => { let _ = (h.version, h.recv_tsbpd_delay, h.send_tsbpd_delay) }
                    .KmReq(km) => { let _ = (km.cipher, km.key_len, km.salt.len()) }
                    .Sid(sid) => { let _ = sid.eq_str("#!::r=live/cam1,m=publish") }
                    _ => {}
                }
            }
        }
        .Nak(nak) => {
            let nit: srt_wire.NakLossIter = nak.entries()
            loop {
                let .Some(entry) = nit.next() else { break }
                let _ = entry.packet_count()
            }
        }
        _ => {}
    },
}
```

### Zero-Alloc Encoding with `SliceSrtWriter`

```blood
let buf: [u8; 256] = [0u8; 256]
let sw: srt_wire.SliceSrtWriter = srt_wire.SliceSrtWriter.new()
sw.begin_handshake_v5(
    mut buf, 1000u32, 0u32, .Aes128, 42u32, 1500u32, 8192u32,
    .Conclusion, 0x1122_3344u32, 0x5566_7788u32, srt_wire.PeerIp.v4(127u8, 0u8, 0u8, 1u8),
)?
sw.write_ext_hs(mut buf, false, srt_wire.SrtHandshakeExt {
    version: srt_wire.SrtVersion.v1_5_4(),
    flags: srt_wire.SrtFlags.from_bits(srt_wire.SRT_FLAG_LIVE_DEFAULT),
    recv_tsbpd_delay: 120u16,
    send_tsbpd_delay: 120u16,
})?
sw.write_ext_sid(mut buf, "#!::r=live/cam1,m=publish")?
sw.end_handshake_v5(mut buf)?
let wire: [u8] = buf[0u64..sw.written_len()]
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `SrtError`, checked math, 31-bit/26-bit modular `seq_*`/`msg_*` arithmetic, and zero-alloc `WordSwappedStrView` |
| `packet.blood` | `DataHeader`, `DataPacketView` (`aad()`), `PacketPosition`, `KeyFlag`, `PacketView`, `parse_packet` |
| `control.blood` | All 10 control types, `HandshakeView`, `HandshakeExtIter`, `SrtHandshakeExt`, `KeyMaterialView`, `AckView`, `NakView`/`NakLossIter`, `DropReqView` |
| `writer.blood` | Zero-alloc `@derive(Copy)` `SliceSrtWriter` and growable `SrtWriter` over `std.bytes.Bytes` |
| `packet_tests.blood` | Data packet bitfields, AAD, modular wrap, word-swapped UTF-8, and truncation/corruption tests |
| `control_tests.blood` | Real Wireshark/Haivision/FFmpeg vectors, all 10 control types, HSv4/v5, KM, ACK, NAK, and error matrix |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip suites, and zero-trap fuzzing |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `srt-protocol` 0.5.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`1576875909098386112`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 188-srt-wire Benchmark Workload (Haivision SRT v1.5 & UDTv4 Binary Wire Protocol)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.185 ms/call | 0.202 ms/call | **Blood 1.09× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1848 KiB | 2136 KiB | -13% |
| **Native ELF binary** (stripped release) | 150.6 KiB | 354.6 KiB | -58% |
| **Release build time** (cold) | 1.6s | 12.2s | 7.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.187 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 12.4 KiB / **5.2 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 9.2 KiB / **4.5 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (1.57s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.09× faster natively** (`0.185 ms` vs `0.202 ms`) and Blood runs **100% freestanding in WASM32** (`0.187 ms`, `4.5 KiB` `Oz` gz, `0` host imports), whereas `srt-protocol` 0.5.1 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -58% native ELF, and -13% Peak RSS.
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

Licensed under the Apache License, Version 2.0 ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for
upstream reference attribution.
