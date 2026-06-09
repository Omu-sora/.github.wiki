# Welcome to the Omu-Sora Wiki 🌀📺

This wiki contains extensive technical documentation, specifications, architectures, and guidelines for the **Omu-Sora Decoupled Media Aggregation Platform**.

Omu is a modular, client-side shell bridging media playback engines (such as Media3 ExoPlayer on Android and custom HTML players on desktop) with decentralized scraper engines (in TypeScript and Kotlin).

---

## 📖 Navigation Index

Select a document below to explore specific parts of the ecosystem:

### 1. 🏗️ [Ecosystem Architecture](ecosystem-architecture.md)
Understand the multi-repo codebase structure, modular scraping pipelines, data separation guidelines, and target repository scopes.

### 2. 🗺️ [Roadmap & Sub-Project Specs](roadmap-phases.md)
Detailed breakdowns of the 4 key stages:
- **Stage 1**: **Ania** (Anime Streaming Client)
- **Stage 2**: **Yomik** (Manga Reader Client)
- **Stage 3**: **Move-Watt** (P2P Movie & TV Client)
- **Stage 4**: **Omu** (Unified Settings and CRDT Multi-Device Sync Layer)

### 3. 🧩 [Parser Specifications](parser-specification.md)
Review abstract typescript interfaces for `OmuMangaParser`, `OmuAnimeParser`, and `OmuMovieParser`. Learn about QuickJS execution environments and parser registry manifests.

### 4. ⚙️ [Local Setup & Developer Guide](local-setup-guide.md)
Find prerequisites, environment configuration policies, dev servers, watch directories, and developer onboarding instructions.

