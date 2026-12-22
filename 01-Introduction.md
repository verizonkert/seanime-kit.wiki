## What is SeanimeKit?

`seanime-kit` (`com.github.verizonkert:seanime-kit`) is a standalone **Kotlin/JVM & Android library** that lets your app discover, install, and run **Seanime manga extensions** (`provider.js` / `provider.ts`) inside an embedded **QuickJS** JavaScript engine.

Think of it like `mihon-kit`, `usagi-kit`, or `aidoku-kit`—but for **Seanime's JavaScript/TypeScript manga ecosystem**.

---

## Why Use SeanimeKit?

| Problem without `seanime-kit` | How `seanime-kit` solves it |
| :--- | :--- |
| Seanime runs extensions in a Go server (Goja), not on Android/Kotlin. | Embeds **QuickJS** (`quickjs-kt`) in pure Kotlin—works on Android and JVM with no server. |
| Seanime marketplaces mix anime, torrents, plugins, and manga together. | `SeanimeRepoParser` filters strictly to `type == "manga-provider"`—only manga shows up. |
| Many Seanime extensions are raw `.ts` (TypeScript) files, which QuickJS can't parse. | `TypeScriptStripper` converts `.ts` to valid JS at runtime—no Node.js or `esbuild` needed. |
| Seanime extensions don't return synopsis, genres, author, or status. | `AniListMetadataEnricher` fetches those **automatically with no user login**. |

---

## What It Provides vs. What Your App Handles

| Handled by `seanime-kit` | Handled by Your App |
| :--- | :--- |
| Fetching & filtering `manga-provider` repos | UI screens, library, bookmarks, & history |
| Downloading, storing, & updating extensions | Downloading/rendering page images in the reader |
| Running JS/TS `search`, `findChapters`, `findChapterPages` | Forwarding `headers` (e.g. `Referer`) in Coil/Glide |
| Enriching manga details from AniList (no login) | Custom Cloudflare WebView bypass (via custom `OkHttpClient`) |

---

## Supported Platforms & Languages

| Target | Minimum Requirement |
| :--- | :--- |
| **Android** | `minSdk` 26+, JDK 17 |
| **JVM (Desktop / Server)** | JDK 17+ |
| **Extension Languages** | JavaScript (`"javascript"`) and TypeScript (`"typescript"`) |
