<div align="center">

# Kisan Micro-ERP — Offline-First Accounting for Small Farms & Traders

**Zero-backend double-entry bookkeeping running 100% in the browser via SQLite-WASM, IndexedDB, and Ed25519-signed backups.**

<p>
  <img src="https://img.shields.io/badge/Status-Phase_1_MVP_Complete_%28QA%27d_on_Android%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `kisan-micro-erp`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `kisan-micro-erp-core`.

## Overview

Kisan Micro-ERP: offline-first double-entry accounting PWA for small farmers and traders using SQLite-WASM, IndexedDB, deterministic voucher parsing, and Ed25519 backups. Public docs & releases.

## Key Capabilities

- **100% Offline-First Architecture**: No backend, no account, and no internet needed for daily ledger operations.
- **True Double-Entry Engine**: Deterministic text/speech-to-voucher parser feeding double-entry journals, Trial Balance, P&L, and Balance Sheet.
- **Local Browser Persistence**: Powered by SQLite compiled to WebAssembly backed by IndexedDB.
- **Tamper-Evident Backups**: Export and restore portable snapshots signed with Ed25519 keys.

## High-Level Architecture

```mermaid
flowchart LR
  Input["Voice / Text Entry"] --> Parser["Deterministic Transaction Parser"]
  Parser --> Engine["Double-Entry Voucher & Ledger Engine"]
  Engine --> DB["SQLite-WASM + IndexedDB"]
  DB --> Reports["Trial Balance · P&L · Balance Sheet · Ed25519 Backup"]
```

## Technology Stack

| Component / Technology |
|---|
| `TypeScript` |
| `React` |
| `PWA` |
| `SQLite-WASM` |
| `IndexedDB` |
| `Ed25519` |

## Latest Updates

### Phase 1 MVP Visual & Reporting Redesign (2026-09-30)
- Completed visual redesign across ledger, reports, settings, and backup workflows; QA verified on physical Android hardware.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
