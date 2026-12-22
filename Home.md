# SeanimeKit Wiki

Complete developer documentation for **SeanimeKit** (`com.github.verizonkert:seanime-kit`) — a standalone, UI-agnostic **Kotlin/JVM & Android** library for discovering, installing, and executing **Seanime-compatible JS/TS manga providers** inside a sandboxed **QuickJS** runtime (`quickjs-kt`), with strict `manga-provider` marketplace filtering and automatic no-login **AniList** metadata enrichment.

> **Why `seanime-kit` exists:** Seanime's community marketplace hosts dozens of active manga providers written in JavaScript and TypeScript (`provider.js` / `provider.ts`), but Seanime itself runs them inside a Go/Goja server and relies on AniList for manga metadata. `seanime-kit` brings that same provider ecosystem to native Kotlin/Android and JVM apps behind a clean `suspend` API, with built-in TypeScript stripping and automatic AniList metadata enrichment.

---

## Key Features

- **Manga-Only Marketplace Filtering (`SeanimeRepoParser`):** Parses Seanime Marketplace JSON indexes (such as `Bas1874/Seanime-Marketplace`) or single `manifest.json` files and keeps **only** `type == "manga-provider"` entries (ignoring anime streams, torrents, and UI plugins).
- **JavaScript & TypeScript Support (`TypeScriptStripper`):** Runs plain `.js` providers natively and strips TypeScript-only syntax from `.ts` providers at runtime—no Node.js or `esbuild` required.
- **Sandboxed Per-Call QuickJS Execution (`SeanimeJsRuntime`):** Fresh QuickJS instance per call with `fetch()` (OkHttp + domain-migration POST redirect preservation), `LoadDoc()` (Jsoup Cheerio-style DOM), `$store` (persistent JSON store), `$getUserPreference`, `$sleep`, `URL`, `URLSearchParams`, `FormData`, `Buffer`, and `atob`/`btoa`.
- **Automatic No-Login AniList Enrichment (`AniListMetadataEnricher`):** Because Seanime providers only return `title` + `image` + `chapters` + `pages`, `SeanimeSource.getMangaDetails()` queries AniList's public GraphQL API anonymously to fill `description`, `genres`, `status`, `author`, `artist`, `rating`, and fallback covers.
- **Pluggable Networking & Updates (`SeanimeKitManager`):** Pass a custom `OkHttpClient` (for Cloudflare/CookieJar/DoH), persistent preferences, and check/apply updates from marketplace feeds.

---

## Quick Navigation

| Section | Topic |
| :--- | :--- |
| [[01. Introduction\|01-Introduction]] | What SeanimeKit is, use cases, platforms, languages, and metadata enrichment |
| [[02. Architecture\|02-Architecture]] | System architecture, project structure, core components, and lifecycle |
| [[03. Installation & Setup\|03-Installation-and-Setup]] | Requirements, GitHub `mvn-repo` / `mavenLocal()` setup, Android & JVM integration |
| [[04. Extension Repository System\|04-Extension-Repository-System]] | Marketplace JSON formats, `manifest.json`, and `SeanimeRepoParser` |
| [[05. Extension Runtime & TypeScript Conversion\|05-Extension-Runtime-and-TypeScript-Conversion]] | QuickJS runtime, `SeanimeJsRuntime`, and `TypeScriptStripper` |
| [[06. Host API Bindings\|06-Host-API-Bindings]] | `fetch`, `LoadDoc`, `$store`, `$getUserPreference`, `URL`, `FormData`, `Buffer` |
| [[07. Extension System\|07-Extension-System]] | `Provider` JS/TS contract, `manifest.json`, and search → chapters → pages flow |
| [[08. Extension Management\|08-Extension-Management]] | `SeanimeKitManager`, install, discovery, updates, persistent store, uninstall |
| [[09. Source API & AniList Enrichment\|09-Source-API]] | `SeanimeSource` methods and `AniListMetadataEnricher` |
| [[10. Data Models & Types\|10-Data-Models-and-Types]] | `SeanimeManifest`, `SeanimeSearchResult`, `SeanimeMangaDetails`, `SeanimeChapterDetails`, `SeanimeChapterPage` |
| [[11. Development & Testing\|11-Development-and-Testing]] | Building from source, unit tests, debugging stripped TS/JS, and sample harnesses |
| [[12. Security & Limitations\|12-Security-and-Limitations]] | Runtime isolation, Cloudflare limits, AniList title matching, and known constraints |
| [[13. Tarina Integration\|13-Tarina-Integration]] | Integrating SeanimeKit into host apps like Tarina (`Source` + `ExtensionLoader` + Coil headers) |
| [[14. References\|14-References]] | Repository, dependencies, release history, and Apache 2.0 license |

### Additional Guides
- [[Repo JSON Examples\|Repo-JSON-Examples]] · [[Ecosystem & Repos\|Ecosystem-and-Repos]] · [[API Reference\|API-Reference]] · [[Troubleshooting\|Troubleshooting]]
