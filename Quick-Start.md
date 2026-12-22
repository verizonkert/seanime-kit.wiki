# Quick Start

Follow these 4 steps to fetch a Seanime repository, install a manga extension, search for a title, and load its details, chapters, and pages.

```kotlin
import com.seanimekit.SeanimeKitManager
import com.seanimekit.SeanimeRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    // 1. Point SeanimeKitManager to a folder where extensions will be saved
    val manager = SeanimeKitManager(File("extensions/seanime"))

    // 2. Fetch a Seanime Marketplace JSON (only manga-provider entries are returned)
    val extensions = SeanimeRepoParser.fetchMangaExtensions(
        "https://raw.githubusercontent.com/Bas1874/Seanime-Marketplace/refs/heads/main/Marketplace/Main.json"
    )
    println("Found ${extensions.size} manga extensions!")

    // 3. Install & load one extension (e.g. MangaDex)
    val target = extensions.first { it.id == "mangadex" }
    val installed = manager.installFromRemote(target)
    val source = manager.getOrLoadSource(installed)

    // 4. Search, load AniList-enriched details, chapters, and pages
    val results = source.search("Solo Leveling")
    val firstManga = results.first()

    val details = source.getMangaDetails(firstManga.id) // auto-enriched via AniList (no login)
    val chapters = source.getChapters(firstManga.id)
    val pages = source.getPages(chapters.first().id)

    println("Title: ${details.title}")
    println("Status: ${details.parsedStatus()} | Rating: ${details.rating}")
    println("Genres: ${details.genres.joinToString()}")
    println("Chapters: ${chapters.size} | First chapter pages: ${pages.size}")
}
```
