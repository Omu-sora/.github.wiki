# Ecosystem Architecture

The Omu platform uses a **multi-repository architecture** rather than a single monolithic project. This strategy keeps visual client layers decoupled from scraping workers and external site scrapers.

---

## 🏗️ Repository Layout

The following tree represents the layout of the Omu-sora organization:

```
Omu-sora/
├── core-parsers/           # TypeScript web-scraping extension registry (desktop/cinema)
│   ├── contracts/          # Shared type contracts for the Tauri desktop layer
│   └── engines/            # Isolated scraping paths (manga, anime, cinema)
│
├── yomik-parsers/          # Native Kotlin manga scraping library
│   ├── src/main/kotlin/    # High-performance Jsoup + OkHttp scraper models
│   └── build.gradle.kts    # Compiles to a native .jar for Android import
│
├── desktop/                # Tauri/Rust desktop client
│   └── src/                # React 18 + Tailwind UI layer with embedded WebTorrent
│
├── mobile-android/         # Native Kotlin Android application (120Hz)
│   ├── java/               # Jetpack Compose UI — Ania, Yomik, Move-Watt screens
│   ├── media-pipeline/     # Media3 ExoPlayer config + header interceptors
│   ├── torrent-engine/     # libtorrent sequential downloader + localhost loopback server
│   └── runtime-bridge/     # QuickJS JNI engine for Move-Watt JS extension execution
│
└── .github/                # Organization profiles & repository configurations
```

---

## 🔄 Decoupled Data Flow Model

Unlike monolithic scrapers where layouts and scrapers share state, Omu implements strict boundaries:

```
┌────────────────────────────────────────────────────────────────────────┐
│                          USER CLIENT LAYER                             │
│       Jetpack Compose (Android)  ◀───▶  Tauri / React (Desktop)        │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                       Requests data / Playback URL
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        DECOUPLED PARSER RUNTIME                        │
│       JVM / Kotlin Class (Yomik)  │   QuickJS Background Thread (Move) │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                              Scrapes Nodes
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        EXTERNAL DATA TARGETS                           │
│        AniList API · MangaDex API · Torrent Swarms · Cyberlockers      │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Isolation**: Visual clients contain zero parsing/scraping logic. They only invoke standardized parser contracts.
2. **Hot-swapping**: Site structural changes only require updating the engine file in `core-parsers` or `yomik-parsers`, publishing a patch, and updating the client client-side without rebuild.
3. **Multi-threading**: Parsers run on dedicated low-priority threads (QuickJS runtimes or background JVM thread pools) to keep the client UI operating at a fluid 120Hz.
