## Repository & Distribution

- **GitHub Repository:** [verizonkert/seanime-kit](https://github.com/verizonkert/seanime-kit)
- **Maven Group / Artifact:** `com.github.verizonkert:seanime-kit`
- **License:** [Apache License 2.0](https://github.com/verizonkert/seanime-kit/blob/main/LICENSE)

## Core Dependencies

| Library | Version | Purpose |
| :--- | :--- | :--- |
| `io.github.dokar3:quickjs-kt` | `1.1.0` | Embedded QuickJS ES2020+ engine for Kotlin/JVM & Android |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core` | `1.10.1` | Async/suspend execution |
| `org.jetbrains.kotlinx:kotlinx-serialization-json` | `1.7.3` | Manifest and provider payload serialization |
| `com.squareup.okhttp3:okhttp` | `4.12.0` | HTTP client for `fetch()`, repo parsing, and AniList GraphQL |
| `org.jsoup:jsoup` | `1.18.1` | HTML DOM parsing backing `LoadDoc()` |
| `org.json:json` | `20240303` | Lightweight JSON parsing for marketplace & AniList responses |

## Release History

- **`0.1.5`:** `LoadDoc` `.attrs()` and iterable `.map()`, `resolveImageUrl()` for relative covers, GitHub `mvn-repo` publishing setup.
- **`0.1.4`:** `$store`, `$sleep`, `Buffer`, `atob`/`btoa`, `URLSearchParams[Symbol.iterator]`, `LoadDoc.children()`, and TypeScript stripper fixes (generics with `;`, function return types, `static` fields, multi-var declarations).
- **`0.1.3`:** Host `$getUserPreference` / `$storeUserPreference` shims, regex literal tokenization, and non-null `expr!` stripping.
- **`0.1.2`:** Fixed ternary `? ... :` preservation after function calls in `TypeScriptStripper`.
- **`0.1.1`:** Added `TypeScriptStripper` for `.ts` Seanime providers.
- **`0.1.0`:** Initial release (QuickJS runtime, `SeanimeRepoParser`, `SeanimeKitManager`, `SeanimeSource`, `AniListMetadataEnricher`).
