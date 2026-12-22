`SeanimeJsRuntime` injects a `HOST_SHIM_JS` preamble and Kotlin/JNI bindings before loading the provider script so standard Seanime providers work out of the box.

## 1. Networking: `fetch(url, init)`
Backed by `OkHttpClient`:
- Supports `method` (`GET`, `POST`, `HEAD`, etc.), `headers`, and `body` (`string`, `FormData` as `MultipartBody`, or `URLSearchParams`).
- **Domain-Migration Redirects:** Preserves `POST` + body on `301`/`302`/`307`/`308` redirects when only the hostname changes (e.g. `3asq.org` → `3asq.online`), preventing AJAX chapter endpoints from breaking.
- Returns `{ ok, status, statusText, url, headers: { get(name) }, text(), json() }`.

## 2. HTML Parsing: `LoadDoc(html)`
Backed by `Jsoup` (`Jsoup.parseBodyFragment`):
```js
const $ = LoadDoc(html);
$(".card").each((i, el) => {
  const title = el.find("h3").text().trim();
  const href = el.find("a").first().attr("href");
  const allAttrs = el.attrs();
});
```
Supported methods on selections: `.find(sel)`, `.children(sel)`, `.first()`, `.last()`, `.eq(idx)`, `.text()`, `.html()`, `.attr(name)`, `.attrs()`, `.length()`, `.each(cb)`, `.map(cb)` (iterable array with `.get()`), `.toArray()`, and `[Symbol.iterator]`.

## 3. Storage & Preferences
- **`$store`**: `get(key)`, `set(key, val)`, `remove(key)`, `clear()`, `keys()`. Values are JSON-serialized and persisted to `store.json` when loaded via `SeanimeKitManager`.
- **`$getUserPreference(key)` / `$storeUserPreference(key, value)`**: Delegates to host-app preference callbacks (defaults to `undefined` / no-op).

## 4. Web & Node Utilities
- **`URL` & `URLSearchParams`**: Full `href`, `protocol`, `host`, `hostname`, `port`, `origin`, `pathname`, `search`, `hash`, `searchParams` (`get`, `getAll`, `has`, `set`, `append`, `delete`, `toString`, `forEach`, `[Symbol.iterator]`).
- **`FormData`**: `append`, `set`, `get`, `getAll`, `has`, `delete`, `forEach`.
- **`Buffer.from(input, encoding)`**: `.toString("utf8" | "base64" | "hex")`, plus global `atob()` and `btoa()`.
- **`$sleep(ms)`**: Non-blocking coroutine `delay(ms)` (clamped to `0..30_000` ms).
- **`console`**: `log`, `info`, `debug`, `warn`, `error`, `trace`.
