<p align="center">
  <img src="https://raw.githubusercontent.com/qnexora/.github/main/assets/qnexora-banner.png?v=2" alt="QNexora — Prepare Before It's Urgent" width="760" />
</p>

# QNexora

Open-source, pure-Rust (`#![deny(unsafe_code)]`) post-quantum cryptography engineering and quantum-exposure auditing for public blockchains.

Every repository under `qnexora` is **chain-isolated**, **dual-licensed `MIT OR Apache-2.0`**, and designed for **offline, zero-trust verification** with zero private-key upload.

---

## Repositories

| Repository | Ecosystem | Focus |
| :--- | :--- | :--- |
| **[bitcoin-pqc-toolkit](https://github.com/qnexora/bitcoin-pqc-toolkit)** | Bitcoin | BIP-362 output public-key exposure classifier, BIP-360 Draft v0.12.1 depth-1 P2MR script-tree validation, NIST FIPS 204/205/206 kernel (`qw-crypto`), and offline CLI (`qw-btc-cli`) with reproducible 10-algorithm block-space benchmarks |
| **[solana-pqc-sdk](https://github.com/qnexora/solana-pqc-sdk)** | Solana | Rust + WebAssembly (`wasm-bindgen`) SDK for 32-byte SHA-256 post-quantum backup-key commitments, fail-closed recovery authorization (`FN-DSA-512`, `ML-DSA-44/65`, `SLH-DSA-128s`), and 1,232-byte IPv6 MTU benchmarks |
| **[ethereum-pqc-audit](https://github.com/qnexora/ethereum-pqc-audit)** | Ethereum / EVM | Offline & Etherscan V2 EIP-7702 (`0xef0100`) delegated-EOA quantum-exposure auditor and trustless, zero-relayer `keccak256` WOTS+ verifier prototype & EIP-7623 EVM gas benchmark |

---

## Engineering Principles

* **Memory Safety:** `#![deny(unsafe_code)]` enforced across all workspaces; all secret key types implement `ZeroizeOnDrop` without `Debug` or `Clone`.
* **Fail-Closed Auditing:** Missing on-chain history is always classified as `UNDETERMINED` / `Unknown` — never downgraded to `Safe`.
* **Engineering Honesty:** Every repository explicitly separates `done_verified` capabilities (reproducible test vectors, benchmarks, and offline verification) from draft-specification assumptions.
* **Security Disclosure:** Please report security-sensitive findings via each repository's `SECURITY.md` and GitHub Private Vulnerability Reporting.
