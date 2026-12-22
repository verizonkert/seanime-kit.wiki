# Supported Extensions

`seanime-kit` supports **any** Seanime `manga-provider` (both JavaScript and TypeScript) that uses the standard `class Provider` contract with `fetch()`, `LoadDoc()`, `URL`, `URLSearchParams`, `FormData`, `Buffer`, `atob`/`btoa`, `$store`, and `$sleep`.

### Factors Affecting Individual Extensions
- **Cloudflare / Anti-Bot Sites:** Sites protected by interactive Cloudflare JS challenges fail under plain OkHttp unless your host app supplies a custom `OkHttpClient` with a WebView cookie/solver interceptor.
- **Login / Config Placeholders:** Extensions requiring user-configured `{{api}}`, `{{weburl}}`, `{{api-key}}`, or account login require `getPreference` to be wired by the host app.
- **FlareSolverr-Dependent Extensions:** Extensions that call `http://127.0.0.1:8191` require a local FlareSolverr instance.
