This guide shows how to connect `seanime-kit` to **your Android or JVM reader app** in 3 steps.

---

## Step 1: Create `SeanimeKitManager` (Share Your `OkHttpClient`)

Initialize `SeanimeKitManager` with your app's extensions folder and shared `OkHttpClient` (so cookies, DNS-over-HTTPS, or Cloudflare interceptors work across all extensions):

```kotlin
val seanimeManager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    httpClient = appOkHttpClient
)
```

---

## Step 2: Wrap `SeanimeSource` in Your App's `Source` Adapter

Map `seanime-kit` models to your app's domain models:

```kotlin
class SeanimeSourceAdapter(
    private val seanimeSource: SeanimeSource
) : AppSource {

    override suspend fun search(query: String, page: Int): PageResult<AppManga> {
        if (page > 1) return PageResult(emptyList(), hasNextPage = false)
        val items = seanimeSource.search(query).map { res ->
            if (res.image != null && res.imageHeaders.isNotEmpty()) {
                SeanimeHeaderRegistry.put(res.image!!, res.imageHeaders)
            }
            res.toAppManga()
        }
        return PageResult(items = items, hasNextPage = false)
    }

    override suspend fun getManga(id: String): AppManga {
        val d = seanimeSource.getMangaDetails(id, enrichWithAniList = true)
        if (d.image != null && d.imageHeaders.isNotEmpty()) {
            SeanimeHeaderRegistry.put(d.image!!, d.imageHeaders)
        }
        return d.toAppManga()
    }

    override suspend fun getChapters(mangaId: String): List<AppChapter> =
        seanimeSource.getChapters(mangaId).map { it.toAppChapter() }

    override suspend fun getPages(chapterId: String): List<AppPage> =
        seanimeSource.getPages(chapterId).map { p ->
            if (p.headers.isNotEmpty()) {
                SeanimeHeaderRegistry.put(p.url, p.headers)
            }
            AppPage(index = p.index, url = p.url, imageUrl = p.url)
        }
}
```

> **Note:** Seanime providers do not have `getPopular()` or `getLatestUpdates()` feeds—mark `supportsPopular = false`, `supportsLatest = false`, `supportsSearch = true`, `supportsFilters = false` in your app's source capabilities.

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
