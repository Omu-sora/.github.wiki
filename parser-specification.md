# Decoupled Parser Specifications

Omu uses a decoupled scraping pipeline. Scrapers are separate entities from client layouts. They must conform to strict TypeScript interfaces representing manga, anime, and cinema sources.

---

## 🔹 TypeScript Interface Definitions

```typescript
// Core Abstract Interface for Manga Extensions
interface OmuMangaParser {
  identifier: string;      // Unique slug (e.g. "mangadex")
  baseUrl: string;         // Base target domain
  search(query: string): Promise<OmuSearchResult[]>;
  getChapters(mangaId: string): Promise<OmuChapter[]>;
  getPageImages(chapterId: string): Promise<string[]>; // Returns clean direct image links
}

// Core Abstract Interface for Anime Extensions
interface OmuAnimeParser {
  identifier: string;      // Unique slug (e.g. "hianime")
  baseUrl: string;
  search(query: string): Promise<OmuSearchResult[]>;
  getEpisodes(animeId: string): Promise<OmuEpisode[]>;
  extractStreamUrl(episodeId: string): Promise<OmuStreamManifest>; // Returns .m3u8 path
}

// Core Abstract Interface for Movie/TV Extensions (Stremio-Style)
interface OmuMovieParser {
  identifier: string;      // Unique slug (e.g. "cyberlocker-cinema")
  baseUrl: string;
  search(query: string): Promise<OmuSearchResult[]>;
  extractStreams(mediaId: string, season?: number, episode?: number): Promise<OmuMovieStream[]>;
}

interface OmuMovieStream {
  sourceName: string;      // e.g. "YTS Torrent Swarm", "Filemoon Cyberlocker"
  quality: "720p" | "1080p" | "4K";
  url: string;             // HTTP stream URL or magnet/infoHash string
  isTorrent: boolean;      // Toggles player execution loop to trigger sequential torrent fetching
}
```

---

## ⚙️ Runtime Bridges & Scraping Mechanics

Depending on the platform and target sub-project, Omu executes parsers in isolated background runtimes:

### 1. TypeScript Scraper Registry (`core-parsers`)
- **Runtime Environment**: Node.js or browser-based event loops.
- **Query Tools**: Cheerio for high-speed HTML/DOM selector mapping.
- **Headless Cryptography**: Background Playwright / Puppeteer instances used to bypass Cloudflare checks and decrypt media tokens.

### 2. Native Kotlin Manga Scraping (`yomik-parsers`)
- **Runtime Environment**: Native Android JVM thread pools.
- **Query Tools**: Jsoup parsing coupled with OkHttp HTTP networking.
- **Compilation**: Compiled to a standalone JVM jar file imported dynamically by the Android client.

### 3. Android JS Extension Engine (`runtime-bridge` in `mobile-android`)
- **Runtime Environment**: Headless QuickJS engine executing inside a background thread pool on Android.
- **Execution Policy**: Avoids heavy WebViews or full node runtimes on mobile, ensuring performance and minimal battery overhead.
