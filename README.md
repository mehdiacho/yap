<div align="center">

<img src="play-assets/icon-512.png" alt="Yap logo" width="84" />

# Yap

**Voice-first idea-capture platform across Android (Kotlin + Jetpack Compose), iOS, Firebase Cloud Functions, and an MCP server exposing captured notes directly to AI agents.**

<p>
  <a href="docs/PRODUCT_SPEC.md"><strong>Product Spec</strong></a>
  ·
  <a href="docs/API_CONTRACT.md">API Contract</a>
  ·
  <a href="docs/LOCAL_BUILDS.md">Local Builds</a>
  ·
  <a href="https://github.com/mehdiacho/yap/issues">Report Bug</a>
</p>

[![Release CI](https://img.shields.io/github/actions/workflow/status/mehdiacho/yap/release.yml?style=flat-square&label=Release%20CI&logo=githubactions&logoColor=white)](https://github.com/mehdiacho/yap/actions/workflows/release.yml)
[![iOS CI](https://img.shields.io/github/actions/workflow/status/mehdiacho/yap/ios.yml?style=flat-square&label=iOS%20CI&logo=apple&logoColor=white)](https://github.com/mehdiacho/yap/actions/workflows/ios.yml)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20MCP-6366F1?style=flat-square)](#architecture)

</div>

---

## Preview

<div align="center">
  <img src="play-assets/feature-1024x500.png" alt="Yap feature graphic" width="900" />
</div>

---

## Features

- **Frictionless Voice Capture:** Native Android (Kotlin + Jetpack Compose Material 3) and iOS clients designed for instant voice-note capture via home-screen widgets, quick tiles, and share targets.
- **Hybrid Transcription Pipeline:** On-device ASR plus cloud transcription and scoring backed by Firebase Cloud Functions (`functions/`).
- **Agent-Ready MCP Server (`mcp/`):** Model Context Protocol server exposing captured thoughts, transcripts, and structured notes directly to AI coding/research agents.
- **Admin & Full Firebase Stack:** Cloud Firestore, Firebase Storage, Auth, security rules (`firestore.rules`, `storage.rules`), and companion admin panel (`admin/`).

---

## Architecture

```mermaid
flowchart LR
    Mobile["Android (Kotlin + Compose)<br/>& iOS Clients"] --> FB["Firebase Backend<br/>(Firestore · Storage · Auth · Functions)"]
    FB --> Admin["Admin Web Console<br/>(admin/)"]
    FB <--> MCP["MCP Server<br/>(mcp/)"]
    MCP <--> Agents["AI Agents"]
```

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Swift_%2F_iOS-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift / iOS" />
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

---

## Repo Layout

```text
yap/
├── app/                 # Native Android app (Kotlin + Jetpack Compose, Material 3)
├── ios/                 # iOS client project
├── functions/           # Firebase Cloud Functions (transcription & backend API)
├── mcp/                 # Model Context Protocol server for agent access
├── admin/               # Admin companion console
├── play-assets/         # App icon & Play Store feature graphics
└── docs/                # Product spec, API contract, design brief & build guides
```

---

## Quick Start

See [docs/LOCAL_BUILDS.md](docs/LOCAL_BUILDS.md) for full Android, iOS, and Firebase setup instructions.

```bash
# Build Android debug APK
./gradlew :app:assembleDebug

# Run Firebase emulators / functions
firebase emulators:start
```

---

## Contributing

Issues and pull requests are welcome.

## License

All Rights Reserved.
