# Unbounded Weight Substrate (UWS)

**A universe-scale, sovereign P2P fabric of homogeneous open weights.**

This repository contains the canonical protocol specifications for the **Unbounded 2D Weight Substrate (UWS)**—a decentralized, zero-consensus, zero-economy storage fabric for unstructured `int32` scalar weights addressed over a 2D `int64 × int64` coordinate space.

---

## Core Thesis

**Sovereignty over everything. Verifiability over agreement.**

UWS eliminates storage scarcity, tokens, and global liveness consensus by partitioning a $2^{128}$-weight coordinate space into $2^{90}$ fixed 1 TiB blocks. Any operator can permanently claim a block in an append-only Hash DAG, serve it on hardware ranging from a 1 TiB RAM machine to a modest NVMe box, and expose verifiable reads and updates over authenticated binary streams.

### Key Properties
* **Fixed 2D Grid:** Global `(x, y)` `int64` coordinates decompose via bit-shifts into `524,288 × 524,288` (`2^19 × 2^19`) blocks of `int32` weights (1 TiB per block). Claims never overlap.
* **Self-Certifying Inventory:** Permanent 256-byte Claim Records ("Deeds") live in a 2-parent BLAKE3 Hash DAG, binding each Block ID to an Ed25519 public key along with optional sequence pointers (`previous`/`next`) and mirror group identifiers (`mirror_id`).
* **Untrusted Discovery, Authenticated Transport:** Mutable IP/port locations are gossiped as signed Endpoint Records. Clients verify the server's `Noise_XX_25519_ChaChaPoly_BLAKE2s` static key directly against the DAG's Ed25519 public key.
* **Deterministic Integer EMA:** Floating-point arithmetic is forbidden. Weights are updated via `NUDGE_BATCH` using a deterministic integer Exponential Moving Average (`max_den`, where `0` denotes read-only) and recorded in a per-weight BLAKE3 WAL hash chain.
* **Matrix-Native Streaming:** `READ_RECT` streams dense 2D slices in row-major 64 KiB chunks directly into FFN and tensor workloads.

---

## Specifications

| Document | Status | Description |
| :--- | :--- | :--- |
| [`RFC-0001.md`](./RFC-0001.md) | Final Draft (v1.0) | Core addressing, 256-byte Claim Record DAG, untrusted DNS, Noise_XX wire protocol, deterministic EMA, and local storage architecture. |

---

## Implementations

This repository houses the protocol specifications only. Implementations live in separate repositories:

* **Reference Node (Rust):** [https://github.com/onyxrev/uws-rust](https://github.com/onyxrev/uws-rust)
* **Reference Client SDK (Python):** *Link TBD*

If you build a compliant node, client, or tooling in another language, feel free to open a pull request to list it here.

---

## Contributing

Feedback, errata, and proposals for future RFCs are welcome via GitHub Issues and Pull Requests. Changes to `RFC-0001.md` should preserve wire compatibility, little-endian byte layouts, and the zero-economy design philosophy.

---

## License

This specification is licensed under the **Apache License, Version 2.0**. See [`LICENSE`](./LICENSE) for details.
