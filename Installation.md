# Installation

See [[03. Installation & Setup|03-Installation-and-Setup]] for full Android and JVM setup details.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://raw.githubusercontent.com/verizonkert/seanime-kit/mvn-repo") }
    }
}

// build.gradle.kts
dependencies {
    implementation("com.github.verizonkert:seanime-kit:0.1.5")
}
```
