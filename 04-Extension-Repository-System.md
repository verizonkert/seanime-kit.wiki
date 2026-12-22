## Seanime Marketplace Format

Seanime extensions are distributed either as:
1. **A Marketplace Index JSON** (array `[ ... ]` or object `{ "extensions": [ ... ] }`, `{ "plugins": [ ... ] }`, `{ "items": [ ... ] }`, or `{ "data": [ ... ] }`)
2. **A single extension `manifest.json`**

Each entry includes a `type` field (`"manga-provider"`, `"onlinestream-provider"`, `"anime-torrent-provider"`, `"plugin"`, etc.) and either `payloadURI` (URL to `.js` or `.ts`) or inline `payload`.

## Manga-Only Filtering (`SeanimeRepoParser`)

`SeanimeRepoParser` ensures **only** `type == "manga-provider"` extensions are returned:

```kotlin
// Fetch and parse a full Marketplace JSON (drops anime, torrents, and plugins)
val mangaExtensions: List<SeanimeRemoteExtension> =
    SeanimeRepoParser.fetchMangaExtensions(
        "https://raw.githubusercontent.com/Bas1874/Seanime-Marketplace/refs/heads/main/Marketplace/Main.json"
    )

// Or parse a raw JSON string directly
val parsed: List<SeanimeRemoteExtension> = SeanimeRepoParser.parseMarketplace(rawJsonString)
```

### Validation Rules in `SeanimeRepoParser`
- Entry `type` must equal `"manga-provider"` (case-insensitive).
- `id` and `name` must be non-blank.
- Either `payloadURI` or inline `payload` must be present.
- Defaults if omitted: `version = "1.0.0"`, `lang = "all"`, `language = "javascript"`.
- Reads `isNSFW` (or `nsfw`) boolean flag.

See [[Repo JSON Examples|Repo-JSON-Examples]] for full JSON payloads.
