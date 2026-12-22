All models live in `package com.seanimekit` ([SeanimeModels.kt](https://github.com/verizonkert/seanime-kit/blob/main/src/main/kotlin/com/seanimekit/SeanimeModels.kt)).

## `SeanimeManifest`
| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `String` | — | Unique extension ID (e.g. `"mangadex"`) |
| `name` | `String` | — | Display name |
| `version` | `String` | `"1.0.0"` | Semantic version string |
| `lang` | `String` | `"all"` | Language code (`"en"`, `"es"`, `"fr"`, `"multi"`, etc.) |
| `icon` | `String?` | `null` | Icon URL |
| `isNsfw` | `Boolean` | `false` | Adult content flag |
| `baseUrl` | `String` | `""` | Optional base URL for resolving relative cover paths |
| `scriptLanguage` | `String` | `"javascript"` | `"javascript"` or `"typescript"` |
| `manifestUri` | `String` | `""` | Remote `manifest.json` URL |
| `author` | `String?` | `null` | Extension author |
| `description` | `String?` | `null` | Extension description |

## `SeanimeSearchResult`
| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `String` | — | Source-specific manga ID/slug |
| `title` | `String` | — | Manga title |
| `synonyms` | `List<String>` | `emptyList()` | Alternate titles (used for AniList fallback matching) |
| `year` | `Int?` | `null` | Release year |
| `image` | `String?` | `null` | Cover image URL |
| `imageHeaders` | `Map<String, String>` | `emptyMap()` | Required HTTP headers (e.g. `Referer`) for loading the cover |

## `SeanimeMangaDetails` & `SeanimeMangaStatus`
| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `""` | Manga ID |
| `title` | `String?` | `null` | Title |
| `description` | `String?` | `null` | Synopsis |
| `author` | `String?` | `null` | Author |
| `artist` | `String?` | `null` | Artist |
| `genres` | `List<String>` | `emptyList()` | Genre list |
| `status` | `String?` | `null` | Raw status string (`parsedStatus()` maps to `SeanimeMangaStatus`) |
| `image` | `String?` | `null` | Cover URL |
| `imageHeaders` | `Map<String, String>` | `emptyMap()` | HTTP headers for cover image |
| `rating` | `Float?` | `null` | 0–10 rating |

`SeanimeMangaStatus` values: `UNKNOWN`, `ONGOING`, `COMPLETED`, `HIATUS`, `CANCELLED`.

## `SeanimeChapterDetails` & `SeanimeChapterPage`
- **`SeanimeChapterDetails`:** `id`, `url`, `title`, `chapter`, `index`, `scanlator?`, `language?`, `updatedAt?`.
- **`SeanimeChapterPage`:** `url`, `index`, `headers: Map<String, String>`.

## `SeanimeSettings`, `SeanimeRemoteExtension`, & `SeanimeExtensionUpdate`
- **`SeanimeSettings`:** `supportsMultiLanguage: Boolean`, `supportsMultiScanlator: Boolean`.
- **`SeanimeRemoteExtension`:** Parsed marketplace entry with `toManifest()`.
- **`SeanimeExtensionUpdate`:** Pairs `installed: InstalledSeanimeExtension` with `remote: SeanimeRemoteExtension`.
