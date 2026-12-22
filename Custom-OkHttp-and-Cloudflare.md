# Custom OkHttp & Cloudflare

Pass a shared `OkHttpClient` to `SeanimeKitManager` to share cookies, DNS-over-HTTPS, or Cloudflare WebView interceptors across all loaded Seanime extensions:

```kotlin
val customClient = OkHttpClient.Builder()
    .cookieJar(myWebViewCookieJar)
    .addInterceptor(myCloudflareInterceptor)
    .followRedirects(false) // recommended so SeanimeJsRuntime handles domain-migration POST redirects
    .build()

val manager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    httpClient = customClient
)
```

> **Note:** Setting `.followRedirects(false)` on your custom `OkHttpClient` allows `SeanimeJsRuntime`'s built-in redirect loop to preserve `POST` + body across domain-migration `301`/`302` redirects.
