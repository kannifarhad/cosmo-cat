# Cosmo

A lightweight, local-first black cat companion inspired by Cosmos. Lives quietly along your Mac's notch or bottom edge to deliver low-frequency relax prompts, quick jokes, and subtle animations—without stealing focus or burning battery.

## Planned Architecture

Core logic is kept platform-agnostic so iPadOS and iOS shells can be added cleanly later without untangling `AppKit` windowing code.

```text
.
├── docs/
│   └── SPEC.md              # Product, UX, and technical requirements
├── assets/
│   ├── animations/          # Decoupled sprite/Lottie assets + manifest
│   └── content/             # Local offline phrase bank (jokes, relax cues)
├── Packages/
│   └── CosmoCore/           # Shared Swift package (state machine, content, settings)
└── Apps/
    ├── CosmoMac/            # macOS menu-bar accessory + floating overlay shell
    └── CosmoMobile/         # (Planned) iOS / iPadOS in-app companion, widgets & Live Activities



Platform Scope
macOS (v1): Transparent, click-through overlay anchored to the MacBook notch (Notch Perch) or bottom screen edge (Horizon), controlled via a lightweight menu-bar icon.

iPadOS & iOS (Planned): In-app companion view, Home/Lock Screen widgets, and session-based Live Activities (iOS Dynamic Island). No always-on-top overlays due to platform sandboxing.

Core Principles
Local-first & private: Zero mandatory cloud calls or telemetry. Offline phrase bank with an optional, pluggable local LLM hook (e.g., Ollama).

Anti-annoyance by default: Pauses during full-screen apps, Focus/DND, screen sharing, idle, and sleep. Non-blocking bubbles only—never modal dialogs.

Low footprint: Minimal CPU/GPU when idle or asleep; animation loops pause when hidden.

Getting Started
Implementation pending. Start with docs/SPEC.md before writing code.

Commits: Conventional Commits (feat:, fix:, chore:, docs:).

Gitignore: Swift / Xcode template (.build/, .swiftpm/, DerivedData/, xcuserdata/, .DS_Store, .env).
