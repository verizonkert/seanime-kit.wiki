## `SeanimeKitManager`

`SeanimeKitManager` manages installing, discovering, updating, caching, and uninstalling Seanime extensions inside an `extensionsRoot` directory.

```kotlin
val manager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    httpClient = customOkHttpClient, // optional: CookieJar, DoH, Cloudflare interceptor
    getPreference = { extId, key -> prefs.getString("$extId:$key", null) },
    setPreference = { extId, key, value -> prefs.edit().putString("$extId:$key", value).apply() }
)
```

### Installing Extensions

- **From a Marketplace Entry (`SeanimeRemoteExtension`):**
  ```kotlin
  val installed = manager.installFromRemote(remoteExt)
  ```
  Validates `type == "manga-provider"`, downloads `payloadURI` (or uses `payload`), and writes `manifest.json` + `provider.js`.

- **From a `manifest.json` URL:**
  ```kotlin
  val installed = manager.installFromManifestUrl("https://.../manifest.json")
  ```

- **From Raw Script + Manifest:**
  ```kotlin
  val installed = manager.installExtension(manifest, scriptContent)
  ```

### Discovery & Loading

```kotlin
val installedList: List<InstalledSeanimeExtension> = manager.listInstalled()
val source: SeanimeSource = manager.getOrLoadSource(installedList.first())
```

`getOrLoadSource()` caches `SeanimeSource` instances in memory and wires a persistent `FileKeyValueStore` (`store.json`) inside each extension's directory.

### Checking & Applying Updates

```kotlin
val updates: List<SeanimeExtensionUpdate> = manager.checkForUpdates(marketplaceUrl)
for (update in updates) {
    manager.updateExtension(update)
}
```

Version comparison uses `SeanimeKitManager.isNewerVersion(candidate, current)` (semantic integer comparison).

### Uninstalling

```kotlin
val removed: Boolean = manager.uninstallExtension("mangadex")
```
Clears the source cache and deletes `<extensionsRoot>/<safeId>/` (including `store.json`).
