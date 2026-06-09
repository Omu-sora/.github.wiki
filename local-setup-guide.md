# Local Setup & Developer Onboarding

This document provides a step-by-step setup guide for building, testing, and contributing to the Omu ecosystem.

---

## 📋 Toolchain Prerequisites

Ensure your system meets the following version specifications before initializing the Omu-Sora environment:

| Runtime | Version | Notes |
|:---|:---|:---|
| **Node.js** | $\ge$ 20 LTS | Version locking recommended via `nvm` |
| **pnpm** | $\ge$ 9 | Activates via Corepack |
| **JDK** | $\ge$ 17 | Required for Android builds |
| **Rust + Cargo** | stable | Required for Tauri desktop compilation |
| **Android Studio** | Hedgehog+ | Required for mobile-android emulator & runtime checks |

---

## 🛠️ Step-by-Step Setup

Follow these commands to clone, build, and start the core parsers development environment:

```bash
# 1. Initialize the Organization Directory
mkdir Omu-sora && cd Omu-sora

# 2. Clone the core parsers repository 
git clone https://github.com/Omu-sora/core-parsers.git

# 3. Synchronize your active node runtimes
nvm install && nvm use && corepack enable

# 4. Install local package maps
cd core-parsers && pnpm install

# 5. Spin up localized development server watcher
pnpm dev
```

---

## 📂 Dev-Data Isolation Policy

To prevent development artifacts, token databases, and sandboxed test media folders from cluttering Git history, Omu enforces a **Dev-Data Isolation Policy**:

- Every project repository compiles all local database files, temporary parsing cache streams, and system logs inside a local directory named `.dev-data/`.
- The `.dev-data/` path is configured in global `.gitignore` rules across all sub-projects.
- Developers should never commit anything located under `.dev-data/` to remote repositories.
