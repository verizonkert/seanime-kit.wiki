# Troubleshooting

### 1. Chapter pages or covers return HTTP `403`
- **Cause:** Many manga CDNs block requests without a matching `Referer` or `User-Agent`.
- **Fix:** Forward `SeanimeChapterPage.headers` and `SeanimeSearchResult.imageHeaders` / `SeanimeMangaDetails.imageHeaders` in your image loader (Coil/Glide/OkHttp).

### 2. `MangaDetails` has `description = null` or `genres = []`
- **Cause:** The provider doesn't implement `getManga()` and AniList didn't find a match for the title (or the title is 18+, which AniList's unauthenticated API filters out).
- **Fix:** Ensure `enrichWithAniList = true` (default) and verify `synonyms` are passed from `search()`.

### 3. `SyntaxError` on a `.ts` provider
- **Cause:** An uncommon TypeScript construct wasn't stripped by `TypeScriptStripper`.
- **Fix:** Inspect `TypeScriptStripper.strip(scriptContent)` to see the generated JS line and update `TypeScriptStripper` if needed.

### 4. Extension throws `Failed to connect to /127.0.0.1:8191` or `403`
- **Cause:** The provider depends on a local FlareSolverr instance or interactive Cloudflare bypass.
- **Fix:** Supply a custom `OkHttpClient` with a WebView cookie/Cloudflare interceptor in `SeanimeKitManager`.

### 5. `checkDebugAarMetadata` fails on Android AGP 8.8.x
- **Cause:** `quickjs-kt-android:1.1.0` targets `compileSdk 37`.
- **Fix:** Upgrade AGP/`compileSdk` or disable `checkDebugAarMetadata` / `checkReleaseAarMetadata` if compiling against SDK 35.
