# Repository JSON Examples

## Marketplace Array (`Main.json`)
`SeanimeRepoParser` keeps `"type": "manga-provider"` and ignores `"onlinestream-provider"`, `"anime-torrent-provider"`, and `"plugin"`:

```json
[
  {
    "id": "mangadex",
    "name": "MangaDex",
    "version": "1.0.3",
    "type": "manga-provider",
    "language": "typescript",
    "lang": "multi",
    "manifestURI": "https://raw.githubusercontent.com/.../manifest.json",
    "payloadURI": "https://raw.githubusercontent.com/.../mangadex.ts",
    "icon": "https://.../icon.png",
    "isNSFW": false
  },
  {
    "id": "ignored-anime-provider",
    "name": "Example Anime",
    "type": "onlinestream-provider",
    "payloadURI": "https://.../anime.js"
  }
]
```

## Single `manifest.json`
```json
{
  "id": "animesama-manga",
  "name": "AnimeSama (Manga)",
  "version": "2.2.0",
  "type": "manga-provider",
  "language": "javascript",
  "lang": "fr",
  "payloadURI": "https://raw.githubusercontent.com/.../provider.js"
}
```
