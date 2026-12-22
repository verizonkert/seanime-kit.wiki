# Extension Preferences & Store

## Persistent `$store`
When loaded through `SeanimeKitManager`, each extension automatically gets a `FileKeyValueStore` saved at `<extensionsRoot>/<safeId>/store.json`. Calls to `$store.get()`, `$store.set()`, `$store.remove()`, `$store.clear()`, and `$store.keys()` persist across app restarts.

## User Preferences (`$getUserPreference` / `$storeUserPreference`)
Provide callbacks to `SeanimeKitManager` to wire extension preferences into your app's `SharedPreferences` or `DataStore`:

```kotlin
val manager = SeanimeKitManager(
    extensionsRoot = File(context.filesDir, "extensions/seanime"),
    getPreference = { extId, key -> prefs.getString("seanime_${extId}_$key", null) },
    setPreference = { extId, key, value ->
        prefs.edit().putString("seanime_${extId}_$key", value).apply()
    }
)
```
