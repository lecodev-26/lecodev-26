<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/hero.svg"><img src="assets/light/hero.svg" alt="LECODEV BUILDS · Software, infrastructure and backend · Barcelona" width="100%"></picture>

<a href="https://nexus-q.link"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-site.svg"><img src="assets/light/b-site.svg" alt="NEXUS-Q website" width="160"></picture></a>&nbsp;<a href="https://github.com/lecodev-26/nexus-q"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-repo.svg"><img src="assets/light/b-repo.svg" alt="NEXUS-Q repository" width="159"></picture></a>&nbsp;<a href="https://lecodev-portafolio.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-web.svg"><img src="assets/light/b-web.svg" alt="Live portfolio" width="144"></picture></a>&nbsp;<a href="mailto:lecodev@outlook.es"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-mail.svg"><img src="assets/light/b-mail.svg" alt="Email me" width="106"></picture></a>

# Founder & Creator of NEXUS-Q

**Your server. Your keys. Your data.**<br>
I build **NEXUS-Q**, an open-source post-quantum cryptography ecosystem in Rust — encryption, signatures, keys and identities you can self-host and audit, with a clear Rust API over carefully integrated cryptographic implementations.

`cargo install nexusq-cli` · [nexus-q.link](https://nexus-q.link) · [🧪 NEXUS-Q Playground](https://nexus-q.link/playground)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/marquee.svg"><img src="assets/light/marquee.svg" alt="Go · Rust · Python · TypeScript · PostgreSQL · Redis · Kubernetes · Docker · MCP · Linux · Termux" width="100%"></picture>

</div>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nexus-q.svg"><img src="assets/light/r-nexus-q.svg" alt="NEXUS-Q · Post-quantum security engine" width="100%"></picture>

</div>

## 🔐 NEXUS-Q — post-quantum security you own

Quantum computers will break today's public-key cryptography, and data captured now can be decrypted later. NEXUS-Q exists so you can migrate **on your own infrastructure**: a Rust engine for data, keys and identities with key lifecycle management, authenticated encryption, signatures, credentials, policy enforcement, audit logging and hardware-provider abstractions — plus the tools, apps and SDKs around it.

**What it protects:** data at rest and in transit, signing keys and identities, certificates, backups and the servers you run yourself.

| | |
|---|---|
| **Hybrid TLS 1.3** | X25519MLKEM768 key establishment in front of your own server (hybrid key establishment with classical certificate authentication) |
| **Algorithms** | ML-KEM-512/768/1024 · ML-DSA-44/65/87 · SLH-DSA · Ed25519 · AES-256-GCM · ChaCha20-Poly1305 · Argon2id |
| **Certificates** | ML-DSA X.509, composite ML-DSA-65 + Ed25519 (RFC 10073) and dual classical + PQ certificates (RFC 9763) |
| **Interoperability** | ML-KEM and ML-DSA parameter sets verified against liboqs in both directions |
| **Inventory** | Scan files and TLS endpoints to find the classical cryptography you still run |

### Release vs. main — honestly labelled

- **Published release: v4.2.0** — GitHub Release plus 10 Rust crates on crates.io; `cargo install nexusq-cli` resolves to 4.2.0. In the published release the RustCrypto backend is the default.
- **Current `main`** is ahead of the release: all ML-KEM/ML-DSA parameter sets in vault/CLI/HTTP, vault cipher migration (AES ↔ ChaCha), composite and dual certificates, liboqs interoperability CI, and the **native ML-KEM/ML-DSA backend as the default** with a clean RustCrypto fallback (`--no-default-features`). None of that is published as a release yet.
- No independent external audit, no FIPS validation and no production-readiness claim — yet. Evidence before marketing.

## 🧩 The NEXUS-Q ecosystem

| Project | What it is | Get it |
|---|---|---|
| **NEXUS-Q Engine** | Core library, CLI and server: hybrid TLS 1.3, vault, keys, identities, inventory, reverse proxy, Docker/Compose | [Repo](https://github.com/lecodev-26/nexus-q) · [crates.io](https://crates.io/crates/nexusq) · [nexus-q.link](https://nexus-q.link) |
| **NEXUS-Q Tools** | 25 independent Rust CLI utilities around the core — install only what you need | [Repo](https://github.com/lecodev-26/nexus-qtools) · [Catalogue](https://nexus-q.link/apps/tools) |
| **NEXUS-Q Vault** | Desktop app (Rust + Tauri 2) to encrypt files and folders, local-first, v0.2.0 early access | [Repo](https://github.com/lecodev-26/nexus-q-vault) · [Downloads](https://github.com/lecodev-26/nexus-q-vault/releases/latest) |
| **NEXUS-Q Sign** | Desktop app for detached ML-DSA-65 document signatures (`.nqsig` sidecars), v0.1.0 early access | [Repo](https://github.com/lecodev-26/nexus-q-sign) · [Downloads](https://github.com/lecodev-26/nexus-q-sign/releases/latest) |
| **NEXUS-Q Password** | Local-first desktop password manager (Argon2id + XChaCha20-Poly1305), no cloud account, v0.1.0 early access | [Repo](https://github.com/lecodev-26/nexus-q-password) · [Downloads](https://github.com/lecodev-26/nexus-q-password/releases/latest) |
| **NEXUS-Q Share** | Desktop app to encrypt files (`.nqshare`) and send them over your trusted LAN, v0.1.0 early access | [Repo](https://github.com/lecodev-26/nexus-q-share) · [Downloads](https://github.com/lecodev-26/nexus-q-share/releases/latest) |
| **NEXUS-Q Web** | `@nexusq/wasm@0.1.0` on npm — Sealed v1 (X-Wing + HKDF-SHA256 + AES-256-GCM) and ML-DSA-65 in the browser, experimental | [npm](https://www.npmjs.com/package/@nexusq/wasm) |
| **SDKs & integrations** | C ABI / C++ native interop; Python, Go, Java, Kotlin, PHP, Ruby, TypeScript, .NET, Swift and Dart bindings in maintenance mode | [Repo](https://github.com/lecodev-26/nexus-q) |

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-tools.svg"><img src="assets/light/h-tools.svg" alt="NEXUS-Q Tools · 25 command-line utilities" width="100%"></picture>

</div>

**25 independent Rust CLI binaries**, each published on crates.io at `0.1.0`, built around the public `nexusq-core` API — diagnostics, hashing, manifests, bundles, integrity seals, encrypted backups, supply-chain reports and more. `cargo install nq-doctor`, `cargo install nq-secure-backup`, … Full list in the [25-tool catalogue](https://nexus-q.link/apps/tools) and the [CLI reference](https://github.com/lecodev-26/nexus-qtools/blob/main/docs/CLI_REFERENCE.md).

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-apps.svg"><img src="assets/light/h-apps.svg" alt="NEXUS-Q Apps · Desktop applications" width="100%"></picture>

</div>

Local-first desktop apps on the NEXUS-Q core — each independent, with its own storage, keys and release cycle. Early access; none of them has had an independent security audit.

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nexus-q-vault.svg"><img src="assets/light/r-nexus-q-vault.svg" alt="NEXUS-Q Vault v0.2.0 · Desktop encrypted file and folder vault" width="100%"></picture>

</div>

Encrypt and decrypt files and folders with **Rust, Tauri 2 and the NEXUS-Q core**: encrypted vault backups, folder-vault manifests, native file pickers. Windows (EXE/MSI), macOS (DMG), Linux (DEB/AppImage). [Downloads](https://github.com/lecodev-26/nexus-q-vault/releases/latest) · [App page](https://nexus-q.link/apps/vault)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nexus-q-sign.svg"><img src="assets/light/r-nexus-q-sign.svg" alt="NEXUS-Q Sign v0.1.0 · Post-quantum document signing" width="100%"></picture>

</div>

Create and verify detached document signatures with **ML-DSA-65** (Rust, Tauri 2, Svelte 5, TypeScript). The original document is never modified — the signature lives in a `.nqsig` sidecar. [Downloads](https://github.com/lecodev-26/nexus-q-sign/releases/latest) · [App page](https://nexus-q.link/apps/sign)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nexus-q-password.svg"><img src="assets/light/r-nexus-q-password.svg" alt="NEXUS-Q Password v0.1.0 · Local-first password manager" width="100%"></picture>

</div>

Keep your credentials in an encrypted vault that never leaves your device — **Argon2id + XChaCha20-Poly1305**, no account and no cloud: strong password generator, categories, tags, favorites, auto-lock and independently encrypted backups. Your master password cannot be recovered. Windows (EXE/MSI), macOS (DMG), Linux (DEB/AppImage). [Downloads](https://github.com/lecodev-26/nexus-q-password/releases/latest) · [App page](https://nexus-q.link/apps/password)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nexus-q-share.svg"><img src="assets/light/r-nexus-q-share.svg" alt="NEXUS-Q Share v0.1.0 · Encrypted file sharing over your LAN" width="100%"></picture>

</div>

Encrypt files into `.nqshare` containers (**Argon2id + XChaCha20-Poly1305**, SHA-256 integrity) and send them directly over your trusted LAN — no server storing your content in the clear. Honest limits: no internet P2P or temporary links yet, the LAN sender is not cryptographically authenticated, and files are capped at 512 MiB. Windows (EXE/MSI), macOS (DMG), Linux (DEB/AppImage). [Downloads](https://github.com/lecodev-26/nexus-q-share/releases/latest) · [App page](https://nexus-q.link/apps/share)

## 🧪 Try it in the browser

> **[🧪 NEXUS-Q Playground — try it live](https://nexus-q.link/playground).** An interactive in-browser demo of the engine: seal and open messages with Sealed v1, sign and verify with ML-DSA-65, and tamper with the bytes to watch the cryptography reject them — all locally in your browser, powered by the NEXUS-Q WebAssembly engine (also distributed as [`@nexusq/wasm`](https://www.npmjs.com/package/@nexusq/wasm)). Experimental demo; don't enter real secrets.

## 🛠️ Technologies & capabilities

`Rust` `ML-KEM` `ML-DSA` `SLH-DSA` `X-Wing` `Hybrid TLS 1.3` `X.509` `RFC 10073` `RFC 9763` `liboqs interop` `Native backend` `WASM` `Docker` `Tauri 2`

Key management and lifecycle, authenticated encryption, post-quantum and hybrid signatures, hybrid certificates, classical-crypto inventory, audit logging, security CI with fuzzing and Miri, documented threat models and a PQC Benchmark Arena.

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-que.svg"><img src="assets/light/h-que.svg" alt="What I do" width="100%"></picture>

</div>

Software, infrastructure and backend engineer in Barcelona. I build the machinery behind the product: post-quantum cryptography first, plus AI gateways, systems languages and self-hosted software.

---

## Other Projects & Contributions

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-proyectos.svg"><img src="assets/light/h-proyectos.svg" alt="Projects" width="100%"></picture>

</div>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-sentinelflow.svg"><img src="assets/light/r-sentinelflow.svg" alt="SENTINELFLOW · Ai gateway and control plane for llms" width="100%"></picture>

</div>

**SentinelFlow** — OpenAI-compatible AI gateway and control plane for teams running several model providers: intelligent routing, provider failover, policies, AI FinOps, security and observability in a single open-source layer. `Go` `PostgreSQL` `Redis` `Docker` `Kubernetes` · V5.0.1 stable, V6 in development · MIT · [Repository](https://github.com/lecodev-26/sentinelflow)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-axiom.svg"><img src="assets/light/r-axiom.svg" alt="AXIOM · Programming language and systems ecosystem" width="100%"></picture>

</div>

**AXIOM** — a general-purpose language with a small syntax and a deep semantic model; long-term goal is its own compiler, runtime, ABI and self-hosted toolchain. Architecture closed, now being implemented. `Python` `Rust` · MIT · [Repository](https://github.com/lecodev-26/axiom)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-dinah.svg"><img src="assets/light/r-dinah.svg" alt="DINAH · Modular Rust runtime, compute and simulation foundation" width="100%"></picture>

</div>

**DINAH** — Rust-first foundation for runtime execution, memory, compute, ECS, deterministic simulation and early networking. Pre-alpha, active development; not a production-ready runtime or game engine. `Rust` · MIT OR Apache-2.0 · [Repository](https://github.com/lecodev-26/dinah) · [Roadmap](https://github.com/lecodev-26/dinah/blob/main/roadmap.md)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-genie.svg"><img src="assets/light/r-genie.svg" alt="GENIE · An ai-powered akinator" width="100%"></picture>

</div>

**GENIE** — a `SKILL.md` that lets an AI guess what you're thinking of, with adaptive questions and a minimal remote MCP server. Nothing to install. `Markdown` `TypeScript` `MCP` · MIT · [Repository](https://github.com/lecodev-26/genie)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-nuvora.svg"><img src="assets/light/r-nuvora.svg" alt="NUVORA · Experimental project" width="100%"></picture>

</div>

**Nuvora** — an experimental project with a Python backend and a JavaScript interface, deployed on Vercel. `Python` `JavaScript` `Vercel` · [Demo](https://nuvora-chi.vercel.app) · [Repository](https://github.com/lecodev-26/nuvora)

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/r-arc.svg"><img src="assets/light/r-arc.svg" alt="ARC · Contributions to the time-series database" width="100%"></picture>

</div>

**Arc contributions** — I contribute to [Arc](https://github.com/Basekick-Labs/arc) by Basekick Labs, an open SQL-native time-series database in Go on DuckDB. **8 PRs merged into Arc `main`** (WAL, file replication, ingestion, retention, tiering), **2 into the Python SDK** and **1 into Arc Launchpad**:

- Arc core: [#1052](https://github.com/Basekick-Labs/arc/pull/1052) filtered manual tier migrations · [#1241](https://github.com/Basekick-Labs/arc/pull/1241) dead config cleanup · [#1053](https://github.com/Basekick-Labs/arc/pull/1053) retention on cold tier · [#1073](https://github.com/Basekick-Labs/arc/pull/1073) immutable rewritten files · [#1051](https://github.com/Basekick-Labs/arc/pull/1051) tiering limit validation · [#1055](https://github.com/Basekick-Labs/arc/pull/1055) WAL database envelope · [#1056](https://github.com/Basekick-Labs/arc/pull/1056) purge only flushed data · [#769](https://github.com/Basekick-Labs/arc/pull/769) host coercion logging
- Python SDK: [#27](https://github.com/Basekick-Labs/arc-client-python/pull/27) scheduler status and controls · [#28](https://github.com/Basekick-Labs/arc-client-python/pull/28) write protocol health and stats
- Launchpad: [#98](https://github.com/Basekick-Labs/launchpad/pull/98) MQTT topic mapping rule objects

<a href="https://github.com/Basekick-Labs/arc/pulls?q=is%3Apr+author%3Alecodev-26+is%3Amerged"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-arcprs.svg"><img src="assets/light/b-arcprs.svg" alt="My PRs in Arc" width="141"></picture></a>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-stack.svg"><img src="assets/light/h-stack.svg" alt="Stack" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/stack.svg"><img src="assets/light/stack.svg" alt="Go, Rust, Python, TypeScript, PostgreSQL, Redis, Docker, Kubernetes, Linux, Termux, MCP, DuckDB, Assembly" width="100%"></picture>

</div>

## 🐍 Contribution Snake

<div align="center">

<img src="https://raw.githubusercontent.com/lecodev-26/lecodev-26/gh-pages/github-contribution-grid-snake-dark.svg" width="95%" alt="GitHub contribution snake" />

</div>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/h-hablemos.svg"><img src="assets/light/h-hablemos.svg" alt="Let's talk" width="100%"></picture>

<a href="mailto:lecodev@outlook.es"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-email2.svg"><img src="assets/light/b-email2.svg" alt="lecodev@outlook.es" width="193"></picture></a>&nbsp;<a href="https://github.com/lecodev-26?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dark/b-repos.svg"><img src="assets/light/b-repos.svg" alt="Repositories" width="132"></picture></a>

<sub>lecodev · Barcelona · © 2026</sub>

</div>
