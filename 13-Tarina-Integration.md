This guide shows how to connect `seanime-kit` to an Android reader app like **Tarina** in 3 steps.

---

## Step 1: Create `SeanimeKitManager` (Share Your `OkHttpClient`)

Initialize `SeanimeKitManager` with your app's extensions folder and shared `OkHttpClient` (so cookies, DNS-over-HTTPS, or Cloudflare interceptors work across all extensions):

```kotlin
val seanimeManager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    httpClient = tarinaOkHttpClient
)
```

---

## Step 2: Wrap `SeanimeSource` in Your App's `Source` Adapter

Map `seanime-kit` models to your app's domain models:

```kotlin
class SeanimeSourceAdapter(
    private val seanimeSource: SeanimeSource
) : Source {

    override suspend fun search(query: String, filters: List<FilterValue>, page: Int): PageResult<Manga> {
        if (page > 1) return PageResult(emptyList(), hasNextPage = false)
        val items = seanimeSource.search(query).map { res ->
            if (res.image != null && res.imageHeaders.isNotEmpty()) {
                SeanimeHeaderRegistry.put(res.image!!, res.imageHeaders)
            }
            res.toTarinaManga()
        }
        return PageResult(items = items, hasNextPage = false)
    }

    override suspend fun getManga(id: String): Manga {
        val d = seanimeSource.getMangaDetails(id, enrichWithAniList = true)
        if (d.image != null && d.imageHeaders.isNotEmpty()) {
            SeanimeHeaderRegistry.put(d.image!!, d.imageHeaders)
        }
        return d.toTarinaManga()
    }

    override suspend fun getChapters(mangaId: String): List<Chapter> =
        seanimeSource.getChapters(mangaId).map { it.toTarinaChapter() }

    override suspend fun getPages(chapterId: String): List<Page> =
        seanimeSource.getPages(chapterId).map { p ->
            if (p.headers.isNotEmpty()) {
                SeanimeHeaderRegistry.put(p.url, p.headers)
            }
            Page(index = p.index, url = p.url, imageUrl = p.url)
        }
}
```

> **Note:** Seanime providers do not have `getPopular()` or `getLatestUpdates()` feeds—set `supportsPopular = false`, `supportsLatest = false`, `supportsSearch = true`, `supportsFilters = false` in `SourceFeatures`.

---

## Step 3: Forward Image Headers in Coil

Many manga CDNs return `403 Forbidden` if `Referer` or `User-Agent` is missing. In your Coil `OkHttpClient` interceptor:

```kotlin
val headers = SeanimeHeaderRegistry.get(request.url.toString())
headers.forEach { (k, v) ->
    if (request.header(k) == null) {
        reqBuilder.header(k, v)
    }
}
```
