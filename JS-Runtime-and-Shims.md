# JS Runtime & Shims

See [[05. Extension Runtime & TypeScript Conversion|05-Extension-Runtime-and-TypeScript-Conversion]] and [[06. Host API Bindings|06-Host-API-Bindings]] for the full runtime and shim reference.

### Quick Summary of Globals Provided to `provider.js` / `provider.ts`
- `fetch(url, init)` (OkHttp + `FormData` + `URLSearchParams` + domain-migration `POST` redirects)
- `LoadDoc(html)` (Jsoup Cheerio-style DOM)
- `$store` (`get`, `set`, `remove`, `clear`, `keys`)
- `$getUserPreference(key)`, `$storeUserPreference(key, value)`
- `$sleep(ms)`
- `URL`, `URLSearchParams`, `FormData`
- `Buffer.from()`, `atob()`, `btoa()`
- `console.{log,info,debug,warn,error,trace}`
