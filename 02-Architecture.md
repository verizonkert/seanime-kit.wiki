## How Everything Connects

SeanimeKit has **7 Kotlin files** organized into 4 simple layers:

```
  1. REPO LAYER          SeanimeRepoParser
                         Fetches Marketplace JSON ──► keeps only "manga-provider"
                                │
  2. MANAGER LAYER       SeanimeKitManager
                         Downloads & saves manifest.json + provider.js + store.json
                         Checks for updates & caches SeanimeSource instances
                                │
  3. SOURCE LAYER        SeanimeSource + AniListMetadataEnricher
                         Exposes search(), getMangaDetails(), getChapters(), getPages()
                         Fills missing synopsis/genres/staff from AniList (no login)
                                │
  4. RUNTIME LAYER       SeanimeJsRuntime + TypeScriptStripper
                         Strips .ts types if needed ──► runs in isolated QuickJS
                         Provides fetch() (OkHttp) & LoadDoc() (Jsoup) to JS
```

---

## What Happens Step-by-Step

1. **User adds a repo URL** → `SeanimeRepoParser.fetchMangaExtensions(url)` downloads the JSON and returns only `manga-provider` entries.
2. **User installs an extension** → `SeanimeKitManager.installFromRemote(ext)` downloads its `.js`/`.ts` script and saves it to `<extensionsRoot>/<id>/`.
3. **User searches a title** → `source.search("Solo Leveling")` spins up a fresh QuickJS sandbox, runs `Provider.search()`, resolves relative cover URLs, and caches the result.
4. **User opens Manga Details** → `source.getMangaDetails(id)` merges the provider's data with AniList's public GraphQL API so the user sees full synopsis, genres, author, artist, status, and rating.
5. **User reads a chapter** → `source.getChapters(id)` lists chapters, and `source.getPages(chapterId)` returns image URLs + any required `Referer` headers.

---

## Source Files Overview

| File | Responsibility |
| :--- | :--- |
| `SeanimeModels.kt` | Data classes (`SeanimeManifest`, `SeanimeSearchResult`, `SeanimeMangaDetails`, `SeanimeChapterDetails`, `SeanimeChapterPage`) |
| `SeanimeRepoParser.kt` | Parses Marketplace / `manifest.json` feeds and filters to `manga-provider` |
| `SeanimeKitManager.kt` | Disk installation, discovery, `store.json` persistence, update checks, and source caching |
| `SeanimeSource.kt` | Clean `suspend` API combining JS calls, cover URL resolution, and AniList enrichment |
| `SeanimeJsRuntime.kt` | QuickJS engine + `fetch`, `LoadDoc`, `$store`, `URL`, `FormData`, `Buffer` shims |
| `TypeScriptStripper.kt` | Strips TypeScript types from `.ts` providers before QuickJS evaluation |
| `AniListMetadataEnricher.kt` | Anonymous AniList GraphQL lookup with in-memory hit/miss caching |
