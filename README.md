<div align="center">

# Kisan Micro-ERP — Offline-First Accounting for Small Farms & Traders

**Zero-backend double-entry bookkeeping running 100% in the browser via SQLite-WASM, IndexedDB, and Ed25519-signed backups.**

<p>
  <img src="https://img.shields.io/badge/Domain-Offline--First_Agri--Fintech-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phase_1_MVP_Complete_%28QA%27d_on_Android%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `kisan-micro-erp`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `kisan-micro-erp-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Small farmers, mandi traders, and micro-agribusinesses need accurate bookkeeping, profit/loss visibility, and auditable backups—but cannot rely on constant internet connectivity, mandatory cloud subscriptions, or complex enterprise ERP interfaces.

### The Solution
**Kisan Micro-ERP** delivers a zero-backend, offline-first Progressive Web App powered by **SQLite compiled to WebAssembly** and **IndexedDB**—turning plain text or phone speech-to-text entries through a deterministic parser into double-entry vouchers, Trial Balances, P&L statements, Balance Sheets, and Ed25519-signed backups.

### Key Capabilities
- **100% Offline-First Architecture**: No backend, no account, and no internet needed for daily ledger operations.
- **True Double-Entry Engine**: Deterministic text/speech-to-voucher parser feeding double-entry journals, Trial Balance, P&L, and Balance Sheet.
- **Local Browser Persistence**: Powered by SQLite compiled to WebAssembly backed by IndexedDB.
- **Tamper-Evident Backups**: Export and restore portable snapshots signed with Ed25519 keys.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Connectivity Requirement** | `0% (100% offline-first)` | Runs locally in browser/Android PWA with no account or server required |
| **Accounting Standard** | `Full double-entry` | Automatic voucher generation -> Trial Balance, P&L, and Balance Sheet |
| **Local Engine** | `SQLite-WASM + IndexedDB` | ACID relational queries right inside the client device |
| **Backup Integrity** | `Ed25519-signed snapshots` | Tamper-evident export/restore across devices; QA verified on Android |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Input["Voice / Text Entry"] --> Parser["Deterministic Transaction Parser"]
  Parser --> Engine["Double-Entry Voucher & Ledger Engine"]
  Engine --> DB["SQLite-WASM + IndexedDB"]
  DB --> Reports["Trial Balance · P&L · Balance Sheet · Ed25519 Backup"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant User as Farmer / Trader (Android PWA)
  participant Parser as Deterministic Tx Parser
  participant Core as Double-Entry Voucher Engine
  participant DB as SQLite-WASM + IndexedDB
  User->>Parser: Speak or type transaction (offline)
  Parser->>Core: Classify accounts & amounts
  Core->>DB: Commit balanced debit/credit rows
  DB-->>User: Instant Trial Balance, P&L & Ed25519 Backup
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Entry: Text or Speech Input
  Entry --> Parsed: Deterministic Classification
  Parsed --> Posted: Balanced Double-Entry Commit
  Posted --> Reported: Generate TB / P&L / Balance Sheet
  Posted --> BackedUp: Export Ed25519-Signed Snapshot
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Deterministic Parser** | Text / Speech -> Vouchers | Parses natural-language farmer/trader entries without calling cloud LLMs. |
| **Double-Entry Ledger** | Strict Accounting Core | Guarantees balanced debits/credits across cash, crop inventory, credit, and expenses. |
| **WASM Storage Layer** | SQLite-WASM + IndexedDB | Persistent local database with fast financial statement aggregation. |
| **Signed Backups** | Ed25519 Cryptography | Portable JSON/DB backup bundles signed for verifiable integrity. |

### Technology Stack
`TypeScript` `React` `PWA` `SQLite-WASM` `IndexedDB` `Ed25519`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phase 1 MVP & Physical Android QA** | `Completed` | Full visual redesign, reports, settings, and signed backup workflows verified. |
| **Phase 2 Voice & Regional Terminology Pack** | `Planned` | Expanded regional crop/mandi vocabulary for deterministic voice parsing. |

### Recent Release Notes

### Public Showcase Split (2026-12-09)
- Privatized core application repository (`kisan-micro-erp-core`); opened public product showcase and release notes.

### Phase 1 MVP Visual & Reporting Redesign (2026-09-30)
- Completed visual redesign across ledger, reports, settings, and backup workflows; QA verified on physical Android hardware.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does Kisan Micro-ERP send farm financial data to any cloud?</strong></summary>

No — all parsing, storage, and reporting happen locally on the user's device.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Active development continues privately in `kisan-micro-erp-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

