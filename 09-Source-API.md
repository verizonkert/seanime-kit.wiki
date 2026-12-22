## `SeanimeSource`

`SeanimeSource` is the main entry point your app uses to query a loaded extension:

```kotlin
val settings: SeanimeSettings = source.getSettings()
val results: List<SeanimeSearchResult> = source.search("Solo Leveling")
val details: SeanimeMangaDetails = source.getMangaDetails(results.first().id, enrichWithAniList = true)
val chapters: List<SeanimeChapterDetails> = source.getChapters(results.first().id)
val pages: List<SeanimeChapterPage> = source.getPages(chapters.first().id)
```

### Automatic Image URL Resolution
`SeanimeSource` resolves relative cover paths returned by `search()` or `getManga()` via `resolveImageUrl()`:
- `https://...` / `http://...` → kept as-is
- `//cdn.example.com/...` → prefixed with `https:`
- `portadas/cover.webp` → resolved against `manifest.baseUrl` if set

---

## `AniListMetadataEnricher`

Standard Seanime `provider.js` files do not return synopsis, genres, author, artist, status, or rating because Seanime fetches those from AniList. `SeanimeSource.getMangaDetails()` bridges this gap automatically:

1. Calls optional JS `Provider.getManga(id)` if defined.
2. Merges cached `SeanimeSearchResult` (`title`, `image`, `imageHeaders`, `synonyms`).
3. If `description`, `genres`, or `status` is still missing (and `enrichWithAniList = true`), calls `AniListMetadataEnricher.enrich(base, synonyms)`:
   - Queries `https://graphql.anilist.co` **anonymously (no OAuth token or API key required)**.
   - Tries `title` first, then each entry in `synonyms`.
   - Populates `description` (HTML stripped), `genres`, `status` (`RELEASING` → `ONGOING`, `FINISHED` → `COMPLETED`, etc.), `author` (Story/Original staff), `artist` (Art staff), `rating` (`averageScore / 10`), and fallback cover `image`.
   - Caches hits in memory and caches misses for 5 minutes (`MISS_TTL_MS = 300_000L`) to avoid repeated network calls.
4. If AniList has no match (e.g. site-exclusive webtoon or 18+ entry), returns the provider's `title`, `image`, `imageHeaders`, and `chapters` unchanged so reading still works.
