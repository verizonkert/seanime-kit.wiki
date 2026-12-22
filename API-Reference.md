# API Reference

Quick index of all public classes and objects in `com.seanimekit`:

- **`SeanimeRepoParser`** — Fetches and parses Marketplace JSON / `manifest.json` feeds, filtering strictly to `type == "manga-provider"`. See [[04. Extension Repository System|04-Extension-Repository-System]].
- **`SeanimeKitManager`** — Installs, discovers, updates, caches, and uninstalls extensions on disk (`manifest.json`, `provider.js`, `store.json`). See [[08. Extension Management|08-Extension-Management]].
- **`SeanimeSource`** — High-level `suspend` API (`getSettings`, `search`, `getMangaDetails`, `getChapters`, `getPages`). See [[09. Source API & AniList Enrichment|09-Source-API]].
- **`SeanimeJsRuntime`** — Low-level QuickJS runner with `fetch`, `LoadDoc`, `$store`, `$getUserPreference`, `URL`, `FormData`, `Buffer`. See [[05. Extension Runtime & TypeScript Conversion|05-Extension-Runtime-and-TypeScript-Conversion]].
- **`TypeScriptStripper`** — Token-aware TS-to-JS stripper (`TypeScriptStripper.strip(source)`). See [[05. Extension Runtime & TypeScript Conversion|05-Extension-Runtime-and-TypeScript-Conversion]].
- **`AniListMetadataEnricher`** — Anonymous AniList GraphQL enricher (`AniListMetadataEnricher.enrich(base, synonyms)`). See [[09. Source API & AniList Enrichment|09-Source-API]].
- **`SeanimeKeyValueStore` / `FileKeyValueStore` / `InMemoryKeyValueStore`** — Persistence backends for `$store`. See [[06. Host API Bindings|06-Host-API-Bindings]].
- **Data Models** — `SeanimeManifest`, `InstalledSeanimeExtension`, `SeanimeRemoteExtension`, `SeanimeExtensionUpdate`, `SeanimeSearchResult`, `SeanimeMangaDetails`, `SeanimeMangaStatus`, `SeanimeChapterDetails`, `SeanimeChapterPage`, `SeanimeSettings`. See [[10. Data Models & Types|10-Data-Models-and-Types]].
