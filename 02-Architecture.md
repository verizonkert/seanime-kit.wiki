## System Architecture

`seanime-kit` is structured as a clean, layered pipeline from remote marketplace JSON down to QuickJS execution and AniList metadata enrichment:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       Host App (Android / JVM)                          │
└───────────────┬─────────────────────────────────────────┬───────────────┘
                │                                         │
                ▼                                         ▼
┌───────────────────────────────┐         ┌───────────────────────────────┐
│      SeanimeRepoParser        │         │      SeanimeKitManager        │
│ • Fetches Marketplace JSON    │         │ • Installs/updates on disk    │
│ • Filters type="manga-provider"         │ • Persists store.json         │
└───────────────┬───────────────┘         │ • Caches SeanimeSource        │
                │                         └───────────────┬───────────────┘
                └───────────────────────┬─────────────────┘
                                        ▼
                        ┌───────────────────────────────┐
                        │         SeanimeSource         │
                        │ • search() + resolveImageUrl  │
                        │ • getMangaDetails()           │
                        │ • getChapters() / getPages()  │
                        └───────┬───────────────┬───────┘
                                │               │
               ┌────────────────┘               └────────────────┐
               ▼                                                 ▼
┌──────────────────────────────┐                 ┌──────────────────────────────┐
│      SeanimeJsRuntime        │                 │   AniListMetadataEnricher    │
│ • TypeScriptStripper (.ts)   │                 │ • Public GraphQL (no login)  │
│ • QuickJS sandbox per call   │                 │ • Fills desc/genres/staff    │
│ • OkHttp fetch + Jsoup DOM   │                 │ • In-memory hit/miss cache   │
└──────────────────────────────┘                 └──────────────────────────────┘
```

## Project Structure

```text
seanime-kit/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── LICENSE                                  # Apache License 2.0
├── README.md
└── src/
    ├── main/kotlin/com/seanimekit/
    │   ├── SeanimeModels.kt                 # Manifest, Search, Details, Chapter, Page, Update models
    │   ├── SeanimeRepoParser.kt             # Marketplace / manifest.json parser (manga-provider only)
    │   ├── SeanimeKitManager.kt             # Disk install, discovery, updates, store, source cache
    │   ├── SeanimeSource.kt                 # High-level suspend Source API + image URL resolution
    │   ├── SeanimeJsRuntime.kt              # QuickJS engine + fetch/LoadDoc/$store/Buffer/URL shims
    │   ├── TypeScriptStripper.kt            # Token-aware TS-to-JS stripper for .ts providers
    │   └── AniListMetadataEnricher.kt       # Anonymous AniList GraphQL metadata enricher
    └── test/kotlin/com/seanimekit/
        └── SeanimeKitTest.kt                # JUnit tests (JS, TS, LoadDoc, store, prefs, repo filter)
```

## Execution Lifecycle

1. **Discovery (`SeanimeRepoParser`):** Fetch a Marketplace JSON or `manifest.json` URL and filter strictly to `type == "manga-provider"`.
2. **Installation (`SeanimeKitManager`):** Download `payloadURI` (or read inline `payload`) and save `manifest.json` + `provider.js` to `<extensionsRoot>/<safeId>/`.
3. **Instantiation (`getOrLoadSource`):** Build a `SeanimeSource` backed by `SeanimeJsRuntime` (with `FileKeyValueStore` at `store.json`, optional custom `OkHttpClient`, and preference callbacks).
4. **Execution (`runProviderCall`):** On each call (`search`, `getChapters`, `getPages`, optional `getManga`), `SeanimeJsRuntime` creates a fresh QuickJS instance, binds host APIs, evaluates `HOST_SHIM_JS` + stripped provider code, awaits the returned Promise, and closes QuickJS.
5. **Enrichment (`getMangaDetails`):** If the provider didn't return `description`, `genres`, or `status`, `AniListMetadataEnricher` queries AniList by `title` and `synonyms` and merges the metadata.
