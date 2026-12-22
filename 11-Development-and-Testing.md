## Building from Source

```powershell
git clone https://github.com/verizonkert/seanime-kit.git
cd seanime-kit
.\gradlew.bat test
```

## Running Unit Tests

Tests live in `src/test/kotlin/com/seanimekit/SeanimeKitTest.kt` and cover:
- Standard JS `Provider` execution (`getSettings`, `search`, `LoadDoc`, `findChapters`, `findChapterPages`).
- `SeanimeKitManager` disk install, discovery, and `SeanimeSource` loading.
- `SeanimeRepoParser` strict filtering (`manga-provider` kept; `onlinestream-provider`, `anime-torrent-provider`, `plugin` dropped).
- `TypeScriptStripper` transpilation (`interface`, `type`, `private`, generics, ternary operators, destructured params).
- Persistent `FileKeyValueStore` (`$store`), `$getUserPreference` / `$storeUserPreference`, `imageHeaders` propagation, and `isNewerVersion()`.

## Debugging TypeScript Stripping

If a `.ts` provider fails with a QuickJS `SyntaxError`, inspect the stripped JavaScript output directly:

```kotlin
val strippedJs = TypeScriptStripper.strip(rawTypeScriptSource)
println(strippedJs)
```

## Publishing Artifacts

```powershell
# Publish to local ~/.m2/repository
.\gradlew.bat publishToMavenLocal

# Generate GitHub mvn-repo artifacts under build/mvn-repo
.\gradlew.bat publishMavenPublicationToMvnRepoRepository
```
