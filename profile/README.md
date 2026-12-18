![DRM3 Labs Open Source — Provenance-first open source infrastructure](banner.png)

# DRM3 Labs — Open Source

**Provenance-first infrastructure for sovereign data, verifiable records, and AI-agent security.**

DRM3 Labs builds systems where every byte of data, every credential boundary, and every published record is cryptographically verifiable — without vendor lock-in, opaque servers, or bloated dependency trees.

Our four tenets: **Sovereignty · Privacy · Equitability · Transparency** ([drm3.io](https://drm3.io))

---

## Featured Open Source Projects

| Repository | Stack | What it does |
|---|---|---|
| **[`drm3-vault`](https://github.com/DRM3Labs-OSS/drm3-vault)** | TypeScript · Node 24 | **Zero-server, zero-dependency encrypted secret vault (`vk`).** X25519 + AES-256-GCM Git envelopes, macOS Touch ID / Windows Hello / Linux PAM gates, ciphertext-enforced AI-agent boundaries, and a hardened localhost Inspector UI. *(Apache-2.0)* |
| **[`drm3-rpc-pool`](https://github.com/DRM3Labs-OSS/drm3-rpc-pool)** | Rust · WASM/TS | **Resilient JSON-RPC failover proxy for any EVM chain.** Point any app at one endpoint for automatic failover, health-aware routing, and rate-limit handling across multiple RPC providers. *(MIT)* |
| **[`morscan.io`](https://github.com/DRM3Labs-OSS/morscan.io)** | TypeScript | **Morpheus AI Block Explorer on Base.** Real-time indexing of providers, models, sessions, staking, and MOR pricing backed by signed provenance receipts. *(FSL-1.1-MIT)* |
| **[`morpheus-ai-base-data`](https://github.com/DRM3Labs-OSS/morpheus-ai-base-data)** | SQLite · DuckDB | **Open, signed snapshots of the Morpheus AI network on Base.** Fifteen queryable tables covering sessions, providers, bids, builder subnets, and economics — verifiable offline. *(CC0)* |
| **[`newsroomfloor-antigravity-plugin`](https://github.com/DRM3Labs-OSS/newsroomfloor-antigravity-plugin)** | TypeScript · MCP | **Google Antigravity plugin for Newsroom Floor.** Run an AI-assisted newsroom over OAuth MCP with 13 managing-editor skills and Ed25519 provenance receipt verification. *(MIT)* |

---

## Engineering Principles

- **Small, auditable codebases:** Zero-dependency TypeScript and Rust tools with strict module size limits and automated verification gates.
- **First-party apps use the same doors as third parties:** Every public tool, schema, and verifier here is what DRM3 runs in production.
- **Cryptographic receipts over trust-me claims:** Whether sealing a secret envelope or signing a network snapshot, verification works offline.

---

### Links
- Website: **[drm3.io](https://drm3.io)**
- Security disclosures: Report privately via **GitHub Security Advisories** on the relevant repository.
