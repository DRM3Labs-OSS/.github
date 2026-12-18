<p align="center">
  <img src="banner.png" alt="DRM3 Labs Open Source" width="100%" />
</p>

<p align="center">
  <a href="https://drm3.io"><img src="https://img.shields.io/badge/drm3.io-17130c?style=for-the-badge" alt="drm3.io" /></a>
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault"><img src="https://img.shields.io/badge/Featured-DRM3%20Vault-FBBF24?style=for-the-badge&logoColor=17130c" alt="Featured: DRM3 Vault" /></a>
  <img src="https://img.shields.io/badge/Dependencies-Zero-05A154?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Provenance-Signed%20Receipts-6B7280?style=for-the-badge" alt="Signed Receipts" />
</p>

<h3 align="center">
  Provenance-first open source for sovereign data, verifiable records, and AI-agent security.
</h3>

<p align="center">
  <em>Sovereignty · Privacy · Equitability · Transparency</em>
</p>

---

## Featured Release — [`drm3-vault`](https://github.com/DRM3Labs-OSS/drm3-vault)

> **Stop letting AI coding agents read your `.env` files.**
> Zero-server, zero-dependency encrypted secret vault in pure Node 24 TypeScript — X25519 + AES-256-GCM Git envelopes, native macOS Touch ID / Windows Hello / Linux PAM gates, ciphertext-enforced AI-agent boundaries, and a hardened localhost Inspector UI (`vk ui`).

<p align="center">
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault">
    <img src="vault-preview.png" alt="DRM3 Vault Inspector — Live AI-Agent Policy Boundary" width="94%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault"><strong>Explore DRM3 Vault →</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault/blob/main/docs/architecture/overview.md">Architecture</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault/blob/main/docs/architecture/threat-model.md">Threat Model</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/DRM3Labs-OSS/drm3-vault/blob/main/docs/product/platforms-and-setup.md">macOS · Windows · Linux Setup</a>
</p>

---

## Open Source Ecosystem

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DRM3Labs-OSS/drm3-vault">drm3-vault</a></h3>
      <p><strong>TypeScript · Node 24 · Apache-2.0</strong></p>
      <p>Zero-server, zero-dependency Git secret vault with X25519 + AES-256-GCM envelopes, native OS keychains &amp; biometrics, ciphertext-enforced AI-agent policy boundaries, and a localhost Inspector UI.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DRM3Labs-OSS/drm3-rpc-pool">drm3-rpc-pool</a></h3>
      <p><strong>Rust · WASM / TS · MIT</strong></p>
      <p>Resilient JSON-RPC failover proxy for any EVM chain. Point any app at one endpoint for automatic failover, health-aware routing, and rate-limit handling across multiple RPC providers.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DRM3Labs-OSS/morscan.io">morscan.io</a></h3>
      <p><strong>TypeScript · FSL-1.1-MIT</strong></p>
      <p>Morpheus AI Block Explorer on Base. Real-time indexing of providers, models, sessions, staking, and MOR pricing — backed by signed provenance receipts.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DRM3Labs-OSS/morpheus-ai-base-data">morpheus-ai-base-data</a></h3>
      <p><strong>SQLite · DuckDB · CC0</strong></p>
      <p>Open, signed snapshots of the Morpheus AI network on Base. Fifteen queryable tables covering sessions, providers, bids, builder subnets, and economics — verifiable offline.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/DRM3Labs-OSS/newsroomfloor-antigravity-plugin">newsroomfloor-antigravity-plugin</a></h3>
      <p><strong>TypeScript · OAuth MCP · MIT</strong></p>
      <p>Google Antigravity plugin for Newsroom Floor: run an AI-assisted newsroom over OAuth MCP with 13 managing-editor skills and offline Ed25519 provenance receipt verification.</p>
    </td>
  </tr>
</table>

---

## How We Build

| Principle | What it means in code |
|---|---|
| **Zero-bloat, auditable core** | Small, strict modules (250-line file caps), zero unnecessary dependencies, and automated cross-platform CI across macOS, Linux, and Windows. |
| **No backstage keys** | First-party DRM3 apps use the exact same public, signed, verifiable doors we ship here. |
| **Offline-verifiable receipts** | From secret envelopes to network snapshots, you can verify integrity locally without trusting a remote server. |

---

<p align="center">
  <a href="https://drm3.io">drm3.io</a> ·
  Security issues? Report privately via <strong>GitHub Security Advisories</strong> on the relevant repository.
</p>
