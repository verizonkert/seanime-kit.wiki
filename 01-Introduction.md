## What is SeanimeKit?

`seanime-kit` is a lightweight, UI-agnostic **Kotlin/JVM library** (`com.github.verizonkert:seanime-kit`) that fetches, installs, and executes **Seanime-compatible manga providers** (`provider.js` / `provider.ts`) in any JVM or Android application using an embedded **QuickJS** JavaScript engine (`io.github.dokar3:quickjs-kt`).

In Seanime's ecosystem, manga providers are lightweight scripts implementing `search`, `findChapters`, and `findChapterPages`. `seanime-kit` gives Kotlin and Android apps a strongly typed `suspend` API (`SeanimeSource`) to run both JavaScript and TypeScript providers without Node.js, Go/Goja, or a WebView—while automatically enriching missing manga metadata via AniList.

## Why Build & Use SeanimeKit?

1. **Decoupled from Seanime's Go Server:** Seanime executes extensions inside a Go server using Goja. `seanime-kit` brings those same extensions to pure Kotlin/Android/JVM apps with zero Go or desktop-server dependencies.
2. **Manga-Only Marketplace Filtering:** Seanime marketplaces bundle anime streaming providers, torrent providers, and UI plugins alongside manga providers. `SeanimeRepoParser` strictly filters for `type == "manga-provider"`, so only manga sources appear in your app.
3. **Built-In TypeScript Stripping:** Many community Seanime manga providers (such as MangaDex, 3asq, Cubari, MangaFire, etc.) are distributed as raw `.ts` files. `TypeScriptStripper` strips TypeScript-only syntax at runtime so QuickJS can execute them directly.
4. **No-Login AniList Metadata Enrichment:** Standard Seanime `MangaProvider` scripts only return `id`, `title`, `synonyms`, `year`, and `image` (no synopsis, genres, author, or status). `AniListMetadataEnricher` automatically queries AniList's public GraphQL API (`https://graphql.anilist.co`) anonymously to populate full manga details.

## Purpose and Use Cases

- **Native Android Manga Readers:** Add 50+ Seanime community manga sources to Jetpack Compose or View-based Android apps (such as Tarina).
- **Multi-Ecosystem Aggregators:** Run Seanime sources alongside `mihon-kit`, `usagi-kit`, `aidoku-kit`, or `mangayomi-kit` behind a unified `Source` abstraction.
- **JVM CLI Tools & Health Checkers:** Test, index, or batch-validate Seanime providers from a headless JVM command line.

## Supported Platforms

| Platform | Requirements | Notes |
| :--- | :--- | :--- |
| **Android** | `minSdk` 26+, Java 17 bytecode | `quickjs-kt` bundles native `.so` libraries for `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`. |
| **JVM (Desktop / Server)** | JDK 17+ (`jvmToolchain(17)`) | Works on Windows, Linux, and macOS with no extra system dependencies. |

## Supported Extension Languages

| `language` in Manifest | Support Status | How It Runs |
| :--- | :--- | :--- |
| `"javascript"` | **First-class** | Executed directly in QuickJS against `HOST_SHIM_JS`. |
| `"typescript"` | **Built-in** | Stripped to ES2020+ JavaScript by `TypeScriptStripper` (auto-detected or flagged via `scriptLanguage`) and executed in QuickJS. |
