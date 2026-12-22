To integrate `seanime-kit` into an Android reader like **Tarina** (which uses a `Source` interface + `ExtensionLoader`):

## 1. Initialize `SeanimeKitManager` with Tarina's `OkHttpClient`

```kotlin
val seanimeManager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    httpClient = tarinaOkHttpClient // shares CookieJar / Cloudflare / DoH
)
```

## 2. Implement a `Source` Adapter (`SeanimeSourceAdapter`)

Map `SeanimeSource` to Tarina's `Source` contract:
- `search(query, filters, page)` → `seanimeSource.search(query)` (for `page == 1`; cache `imageHeaders` in a `SeanimePageHeaderRegistry` for Coil).
- `getManga(id)` → `seanimeSource.getMangaDetails(id, enrichWithAniList = true)` mapped to `Manga`.
- `getChapters(mangaId)` → `seanimeSource.getChapters(mangaId)` mapped to `List<Chapter>`.
- `getPages(chapterId)` → `seanimeSource.getPages(chapterId)`, recording each page's `headers` (`Referer`, `User-Agent`) so your reader's image loader forwards them.
- `getPopular(page)` / `getLatestUpdates(page)` → best-effort `search("")` or `PageResult(emptyList(), false)`, with `SourceFeatures(supportsPopular = false, supportsLatest = false, supportsSearch = true, supportsFilters = false)`.

## 3. Forward Image Headers in Coil

In your `ImageLoader` OkHttp interceptor:
```kotlin
val headers = SeanimeHeaderRegistry.get(request.url.toString())
headers.forEach { (k, v) ->
    if (request.header(k) == null) reqBuilder.header(k, v)
}
```
