## Sandbox & Security

- **Per-Call QuickJS Isolation:** Each `SeanimeJsRuntime` call creates a fresh `QuickJs` context, evaluates `HOST_SHIM_JS` + the provider script, awaits the Promise, and closes the runtime in `finally`. Extensions cannot access Android `Context`, the filesystem, or other extensions' memory.
- **Scoped Persistence:** Each extension's `$store` is isolated to its own `<extensionsRoot>/<safeId>/store.json`.
- **Untrusted Scripts:** Marketplace extensions are community-authored JavaScript/TypeScript. Only install extensions from repositories you trust.

## Known Limitations

1. **No Popular / Latest Feeds or Filters:** Seanime's `MangaProvider` interface only defines `search({ query, year })`, `findChapters(id)`, and `findChapterPages(id)`. It has no `getPopular()`, `getLatestUpdates()`, or filter schema.
2. **Cloudflare / Anti-Bot Protection:** The default `OkHttpClient` cannot solve interactive Cloudflare JS challenges or talk to local FlareSolverr (`127.0.0.1:8191`). Plug in a custom `OkHttpClient` with a WebView cookie interceptor in the host app if needed.
3. **Config-Template & Login-Only Providers:** Providers containing placeholders like `{{api}}`, `{{weburl}}`, or `{{api-key}}` require the host app to supply values via `getPreference` (and a settings UI).
4. **AniList Title Matching & 18+ Titles:** `AniListMetadataEnricher` matches by `title` and `synonyms` against AniList's public API. Obscure/localized titles may miss, and AniList's unauthenticated API filters out `isAdult: true` entries.
5. **Best-Effort TypeScript Stripping:** `TypeScriptStripper` handles standard Seanime provider TypeScript syntax without Node/esbuild, but exotic TS constructs (such as `enum` with runtime reverse-mapping or `namespace` blocks) are not supported.
