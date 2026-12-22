# Quick Start

```kotlin
import com.seanimekit.SeanimeKitManager
import com.seanimekit.SeanimeRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    val manager = SeanimeKitManager(File("extensions/seanime"))

    // 1. Fetch only manga-provider extensions from a Seanime Marketplace
    val extensions = SeanimeRepoParser.fetchMangaExtensions(
        "https://raw.githubusercontent.com/Bas1874/Seanime-Marketplace/refs/heads/main/Marketplace/Main.json"
    )

    // 2. Install & load one (e.g. MangaDex)
    val target = extensions.first { it.id == "mangadex" }
    val installed = manager.installFromRemote(target)
    val source = manager.getOrLoadSource(installed)

    // 3. Search, get AniList-enriched details, chapters, and pages
    val results = source.search("Solo Leveling")
    val details = source.getMangaDetails(results.first().id)
    val chapters = source.getChapters(results.first().id)
    val pages = source.getPages(chapters.first().id)

    println("${details.title} (${details.parsedStatus()}) - ${chapters.size} chapters, ${pages.size} pages")
}
```
