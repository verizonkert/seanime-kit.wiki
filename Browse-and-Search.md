# Browse & Search

Seanime `manga-provider` scripts do not have Popular or Latest feeds—they expose `search(query, year)`:

```kotlin
val results = source.search(query = "Solo Leveling", year = null)
for (item in results) {
    println("${item.title} [id=${item.id}] cover=${item.image} headers=${item.imageHeaders}")
}
```

When rendering `item.image` in Android (Coil/Glide), attach `item.imageHeaders` if non-empty.
