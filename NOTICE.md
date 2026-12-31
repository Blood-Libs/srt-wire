# NOTICE

`srt_wire` (`Blood-Libs/srt-wire`) is an independent, clean-room pure Blood implementation of the
Haivision SRT (Secure Reliable Transport v1.5) and UDTv4 binary wire protocol codec, featuring
zero-allocation packet views, streaming iterators, and canonical slice/growable encoders.

## Upstream Reference Studied

- **Project:** `russelltg/srt-rs` (crate `srt-protocol` `0.5.1`)
  - **Repository:** <https://github.com/russelltg/srt-rs>
  - **Commit SHA studied:** `91170c65bc61beeb0df658f961e2431470ad51a7` (matches crates.io `srt-protocol 0.5.1`)
  - **Original Author:** Russell Greene (`russelltg`) and contributors
  - **Original License:** `Apache-2.0`

## Specifications Implemented

- **Haivision SRT Protocol Technical Overview / Internet-Draft (`draft-sharabayko-srt-01`, SRT v1.5):**
  - 16-byte Data Packet (`F = 0`) and Control Packet (`F = 1`) headers, AES-GCM AAD derivation
  - Handshake v5 (`Induction`, `Waveahand`, `Conclusion`, `Agreement`, Core/Server/User Rejections)
  - SRT v5 Handshake Extensions: `HSREQ` (`1`), `HSRSP` (`2`), HaiCrypt `KMREQ` (`3`) / `KMRSP` (`4`)
    (`SIGN = 0x2029`, AES-128/192/256 CTR & GCM, Even/Odd/Both wrapped keys), 32-bit LE word-swapped
    `SID` (`5`), `Congestion` (`6`), `Filter` (`7`), and Socket `Group` (`8`)
  - Light/Small/Full `ACK`, compressed `NAK` loss lists (singletons + wrap-aware ranges),
    `KeepAlive`, `CongestionWarning`, `Shutdown`, `ACKACK` (`ACK2`), `DropReq`, `PeerError`, and
    `0x7FFF` UserDefined SRT control packets
- **UDTv4 Protocol (`draft-gg-udt-03`):**
  - UDTv4 Handshake (`version = 4`, `Stream`/`Datagram` socket types), 31-bit modular sequence numbers,
    26-bit modular message numbers, and IPv4 little-endian / IPv6 big-endian peer address encoding.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
