## Requirements

- **JDK:** 17+ (`jvmToolchain(17)`)
- **Kotlin:** 2.1+ / 2.4+ (library built with Kotlin `2.4.21` to match `quickjs-kt:1.1.0`)
- **Android (if used on Android):** `minSdk` 26+, `android.useAndroidX=true`

## Option 1: GitHub Maven Repository (`mvn-repo`)

Add the `seanime-kit` `mvn-repo` repository to `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://raw.githubusercontent.com/verizonkert/seanime-kit/mvn-repo") }
    }
}
```

Add the dependency in your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:seanime-kit:0.1.5")
}
```

## Option 2: Local Maven (`publishToMavenLocal`)

If you are developing `seanime-kit` locally alongside your app:

```powershell
git clone https://github.com/verizonkert/seanime-kit.git
cd seanime-kit
.\gradlew.bat publishToMavenLocal
```

Then add `mavenLocal()` to `settings.gradle.kts` and depend on `com.github.verizonkert:seanime-kit:<version>`.

## Android Integration Notes

- Add internet permission in `AndroidManifest.xml`:
  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  ```
- **Image Headers:** Always forward `SeanimeSearchResult.imageHeaders`, `SeanimeMangaDetails.imageHeaders`, and `SeanimeChapterPage.headers` (especially `Referer` and `User-Agent`) in your Coil/Glide/OkHttp image loader to avoid `403` errors from manga CDNs.
- **AAR Metadata Check (AGP 8.x):** `quickjs-kt-android:1.1.0` targets `compileSdk 37`. If your Android module compiles against SDK 35 on AGP 8.8.x, either use a newer AGP/compileSdk or disable `checkDebugAarMetadata` / `checkReleaseAarMetadata` if needed.
