# SeanimeKit Wiki

**SeanimeKit** (`com.github.verizonkert:seanime-kit`) lets any **Kotlin/JVM or Android app** run **Seanime manga extensions** (`provider.js` and `provider.ts`)—without needing Seanime's desktop server, Go, or Node.js.

---

## In Simple Terms: What Does It Do?

1. **Reads Seanime Repos (Manga Only):** Give it a Seanime Marketplace URL, and it filters out anime, torrents, and plugins so **only manga extensions** are shown.
2. **Runs Both `.js` and `.ts` Extensions:** Executes JavaScript directly in an embedded QuickJS engine and automatically strips TypeScript syntax from `.ts` extensions.
3. **Fills Missing Manga Details Automatically:** Seanime extensions only return a manga's title, cover, chapters, and pages. SeanimeKit quietly fetches the **synopsis, genres, author, artist, status, and rating** from AniList's public API (**no login needed**).

```
  Marketplace JSON ──► SeanimeRepoParser (keeps only manga-provider)
                             │
                             ▼
                       SeanimeKitManager (downloads & saves provider.js + store.json)
                             │
                             ▼
                       SeanimeSource
                        ├── search() / getChapters() / getPages() ──► QuickJS (+ TypeScriptStripper)
                        └── getMangaDetails() ──────────────────────► Provider + AniList (no login)
```

---

## 5-Minute Start

New to SeanimeKit? Start here:
1. **[[Installation|Installation]]** — Add the `mvn-repo` URL and dependency to Gradle.
2. **[[Quick Start|Quick-Start]]** — Copy-paste working Kotlin example (search → details → chapters → pages).
3. **[[Your App Integration|13-App-Integration]]** — Wire `SeanimeKitManager` + `SeanimeSource` into your Android reader app.

---

## Full Documentation

| Section | What You'll Learn |
| :--- | :--- |
| [[01. Introduction\|01-Introduction]] | Why SeanimeKit exists, what problems it solves, and supported platforms |
| [[02. Architecture\|02-Architecture]] | How all 7 classes fit together and what happens on every call |
| [[03. Installation & Setup\|03-Installation-and-Setup]] | Gradle setup, Android requirements, and image header tips |
| [[04. Extension Repository System\|04-Extension-Repository-System]] | How `SeanimeRepoParser` reads Marketplace JSONs and filters manga-only |
| [[05. Extension Runtime & TypeScript Conversion\|05-Extension-Runtime-and-TypeScript-Conversion]] | How QuickJS + `TypeScriptStripper` run `.js` and `.ts` files |
| [[06. Host API Bindings\|06-Host-API-Bindings]] | Built-in globals (`fetch`, `LoadDoc`, `$store`, `URL`, `FormData`, `Buffer`) |
| [[07. Extension System\|07-Extension-System]] | How a Seanime `Provider` script is structured and stored on disk |
| [[08. Extension Management\|08-Extension-Management]] | Installing, listing, updating, and uninstalling extensions with `SeanimeKitManager` |
| [[09. Source API & AniList Enrichment\|09-Source-API]] | How `SeanimeSource` + `AniListMetadataEnricher` build full manga details |
| [[10. Data Models & Types\|10-Data-Models-and-Types]] | Every Kotlin model and field explained |
| [[11. Development & Testing\|11-Development-and-Testing]] | Running unit tests, debugging stripped TS, and publishing locally |
| [[12. Security & Limitations\|12-Security-and-Limitations]] | Sandboxing, Cloudflare limits, and what the host app handles |
| [[13. Your App Integration\|13-App-Integration]] | Step-by-step Android `Source` adapter + Coil header forwarding |
| [[14. References\|14-References]] | Dependencies, release history, and Apache 2.0 license |

### Quick Guides
- [[API Reference|API-Reference]] · [[Browse & Search|Browse-and-Search]] · [[Details & Reader|Details-and-Reader]] · [[Custom OkHttp & Cloudflare|Custom-OkHttp-and-Cloudflare]] · [[Troubleshooting|Troubleshooting]]
