## Why `AniListMetadataEnricher` Exists

Seanime `provider.js` files **do not** return manga synopsis, genres, author, artist, status, or rating—they only return `id`, `title`, `synonyms`, `year`, and `image` from `search()`, plus chapters and pages.

To make sure your app's **Manga Details** screen isn't empty, `SeanimeSource.getMangaDetails()` automatically combines both:

```
  Provider search() / getManga()       AniList Public GraphQL API (No Login!)
  ──────────────────────────────       ──────────────────────────────────────
  • id & url                           • description (synopsis)
  • title & synonyms          ──────►  • genres
  • cover image & imageHeaders         • status (ONGOING / COMPLETED / etc.)
  • chapters & pages                   • author & artist
                                       • rating (0–10) & fallback cover
```

- **No Login Required:** AniList's public GraphQL API (`https://graphql.anilist.co`) allows anonymous read queries—users never have to sign in.
- **What if AniList doesn't have the manga?** (e.g., an obscure webtoon or 18+ title): `getMangaDetails()` still returns the provider's `title`, `image`, `imageHeaders`, and `chapters` so the user can still read normally.

---

## Using `SeanimeSource`

```kotlin
// 1. Check provider capabilities
val settings: SeanimeSettings = source.getSettings()

// 2. Search by title (relative image paths are automatically resolved against baseUrl)
val results: List<SeanimeSearchResult> = source.search("Solo Leveling")

// 3. Get full details (with automatic AniList enrichment; set false to skip AniList)
val details: SeanimeMangaDetails = source.getMangaDetails(
    mangaId = results.first().id,
    enrichWithAniList = true
)

// 4. Get chapters & pages
val chapters: List<SeanimeChapterDetails> = source.getChapters(results.first().id)
val pages: List<SeanimeChapterPage> = source.getPages(chapters.first().id)
```

### How Caching Works
- `search()` caches `SeanimeSearchResult` (including `synonyms` and `imageHeaders`) in memory so `getMangaDetails()` can use them without an extra JS call.
- `AniListMetadataEnricher` caches AniList hits in memory and caches misses for **5 minutes** (`300_000 ms`) to avoid hammering AniList.
