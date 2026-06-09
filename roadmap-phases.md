# Roadmap & Sub-Project Specifications

The roadmap of the Omu ecosystem is structured into 4 stages, advancing from local readers to peer-to-peer cinema streaming, and ending in unified CRDT state synchronization.

---

## 🔹 Stage 1 — Ania (Anime Streaming Client)

**Primary Objective**: Establish fluid anime playback streams from public mirrors (HiAnime, AniWave, AniWatch) with custom UI overlays and interceptors.

### Key Features
- **Dynamic Mirror Interception**: Extracts clean `.m3u8` playlists directly from stream host networks. Bypasses tracking scripts and popups client-side.
- **Custom ExoPlayer Skins**: Custom Android playback control overlays, implementing:
  - Skip-intro macro triggers.
  - Dual-track Sub/Dub switching.
  - Frame-accurate video seeking.
- **SQLite WAL Bookmarks**: Multi-threaded bookmark updates utilizing Write-Ahead Logging (WAL) configuration to prevent UI blocking.

---

## 🔹 Stage 2 — Yomik (Manga Reader Client)

**Primary Objective**: Deliver vertical scrolling manga sessions backed by memory recycling to avoid Out-Of-Memory (OOM) failures.

### Key Features
- **Compose LazyColumn Recycler**: Memory footprint limits the layout engine to render a maximum of three high-resolution sheets simultaneously.
- **Coil-Isolated Bitmaps**: Actively recycles off-screen bitmap buffers to prevent memory leaks during rapid paging.
- **Unified Discovery**: Interfaces directly with the AniList GraphQL API to manage discover matrices, banner layouts, and progress trackers.
- **yomik-parsers integration**: Uses a custom, decoupled Kotlin/JVM scraping engine dependency.

---

## 🔹 Stage 3 — Move-Watt (Cinema Layer)

**Primary Objective**: Decentralized movies and TV streaming via sequential torrenting and cyberlocker decryption.

### Key Features
- **Sequential P2P Streaming**: Integrated custom `libtorrent` (mobile) and WebTorrent (desktop) engines that request torrent chunks sequentially. Users stream magnet links immediately without pre-downloading.
- **Local Loopback Proxy**: Launches a localized loopback cache endpoint (e.g. `http://localhost:8080`) mapping sequential torrent segments to a static video path consumable by standard players.
- **Cyberlocker Stream Decryptor**: Resolves cyberlocker media links (e.g., Filemoon, Vidplay) through client-side decryption routines.
- **QuickJS JNI Runtime**: Executes TypeScript/JavaScript scraping extensions inside an embedded headless QuickJS worker thread on Android.

---

## 🔹 Stage 4 — Omu (Unified Platform)

**Primary Objective**: Govern modular parsers, unify configurations, and automatically sync progress states cross-device.

### Key Features
- **Parser Governance**: Implements standard parser manifests (`manifest.json`) and automated CI tests to ensure all custom parsers conform to communication contracts.
- **Ecosystem Sync**: Unified sync layer bridging AniList, Trakt.tv, and local databases.
- **CRDT Synchronization**: Integrates Last-Write-Wins (LWW) Element-Set CRDT logic to resolve state conflicts during offline multi-device merges.
- **Sandboxed request proxies**: Prevents third-party scripts from reading sandboxed user environments.
