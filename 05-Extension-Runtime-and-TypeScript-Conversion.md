## QuickJS Runtime (`SeanimeJsRuntime`)

`SeanimeJsRuntime` executes each provider method in a **fresh, isolated QuickJS instance** via `quickJs(Dispatchers.IO)` and bridges async JS Promises back to Kotlin coroutines using `CompletableDeferred`:

```kotlin
val runtime = SeanimeJsRuntime(
    scriptContent = script,
    httpClient = customOkHttpClient,       // optional
    isTypeScript = true,                   // or auto-detected
    store = FileKeyValueStore(storeFile),  // optional persistent $store
    getPreference = { key -> ... },        // optional $getUserPreference
    setPreference = { key, value -> ... }  // optional $storeUserPreference
)
```

### Exposed Methods
- `getSettings(): SeanimeSettings`
- `search(query: String, year: Int? = null): List<SeanimeSearchResult>`
- `findChapters(mangaId: String): List<SeanimeChapterDetails>`
- `findChapterPages(chapterId: String): List<SeanimeChapterPage>`
- `findMangaDetails(mangaId: String): SeanimeMangaDetails?` (calls optional `getManga(id)` if defined)

---

## TypeScript Support (`TypeScriptStripper`)

Many Seanime marketplace providers are written in TypeScript (`.ts`) rather than compiled `.js`. When `isTypeScript = true` (from `manifest.scriptLanguage == "typescript"`) or `looksLikeTypeScript(src)` matches, `SeanimeJsRuntime` runs `TypeScriptStripper.strip(src)` lazily once before evaluating in QuickJS.

### What `TypeScriptStripper` Handles
- **Declarations:** Top-level `interface Foo { ... }`, `type Foo = ...`, and `declare ...` statements.
- **Class Syntax:** `implements Foo, Bar` and `private` / `public` / `protected` / `readonly` modifiers (while keeping `static` intact).
- **Annotations:** Variable types (`let x: any[] | null = null`, multi-var `const a = 1, b: number[] = []`), parameter types (including multi-line and destructured `({ query }: QueryOptions)`), return types (`): Promise<SearchResult[]>`), and function types (`): (c: number) => number`).
- **Expressions & Generics:** Generic calls (`$store.get<{ at: number; data: T }>(key)`), `as Type` casts, optional `?:` parameters/properties, and non-null `expr!` assertions.
- **Safe Tokenization:** Preserves string literals, template literals, comments, regex literals (`/.../flags`), object literals (`{ key: val }`), and ternary expressions (`cond ? a : b`).
