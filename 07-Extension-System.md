## Seanime `MangaProvider` Contract

Every Seanime manga extension defines a `class Provider` implementing:

```typescript
class Provider {
  getSettings(): Settings
  async search(opts: { query: string; year?: number }): Promise<SearchResult[]>
  async findChapters(mangaId: string): Promise<ChapterDetails[]>
  async findChapterPages(chapterId: string): Promise<ChapterPage[]>

  // Optional SeanimeKit extension:
  async getManga?(mangaId: string): Promise<SeanimeMangaDetails>
}
```

## On-Disk Bundle Layout

When installed via `SeanimeKitManager`, each extension lives in its own directory under `<extensionsRoot>/<safeId>/`:

```text
<extensionsRoot>/
└── mangadex/
    ├── manifest.json    # Serialized SeanimeManifest
    ├── provider.js      # Raw JS or TS provider script
    └── store.json       # Persistent $store key-value data (created on demand)
```

## End-to-End Execution Flow

1. **Search:** `source.search(query)` → calls `Provider.search({ query, year })`, resolves relative `image` URLs against `baseUrl`, and caches `SeanimeSearchResult` (including `synonyms` and `imageHeaders`).
2. **Details:** `source.getMangaDetails(mangaId)` → calls optional `Provider.getManga(mangaId)` if present, merges cached search data, and enriches missing `description`, `genres`, `status`, `author`, `artist`, `rating`, and cover via `AniListMetadataEnricher`.
3. **Chapters:** `source.getChapters(mangaId)` → calls `Provider.findChapters(mangaId)` returning ordered `SeanimeChapterDetails`.
4. **Pages:** `source.getPages(chapterId)` → calls `Provider.findChapterPages(chapterId)` returning `SeanimeChapterPage` items with image URLs and required HTTP `headers`.
