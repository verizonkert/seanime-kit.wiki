# Details & Reader

```kotlin
// 1. Fetch enriched manga details (AniList fills description, genres, status, author, artist, rating)
val details = source.getMangaDetails(mangaId, enrichWithAniList = true)

// 2. Fetch chapters
val chapters = source.getChapters(mangaId)

// 3. Fetch pages for a chapter
val pages = source.getPages(chapters.first().id)
for (page in pages) {
    // Forward page.headers (e.g. Referer, User-Agent) in your image loader!
    loadImage(url = page.url, headers = page.headers)
}
```
