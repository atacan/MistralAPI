Generate the Swift code and operation security metadata with `make regenerate`.
The Python bootstrapper transforms `original_openapi.yaml`, applies
`openapi-overlay.yaml`, and preserves editable scaffold files. Dependency source
is available under `.build/checkouts/`.

The package exposes `MistralAPITypes` and `MistralAPI`, with package traits
`URLSession` (default) and `AsyncHTTPClient` (opt-in) gating transport dependencies
and factories in `Sources/MistralAPI/`. Keep transport imports guarded by
`#if URLSession` / `#if AsyncHTTPClient` and out of Types. Shared authentication
lives under `Sources/MistralAPI/Authentication/`; never edit
`Authentication/GeneratedSecurity/OperationSecurity.swift` manually.

The generator configurations intentionally select only `audio.transcriptions`.
Preserve their filters, the custom model identifiers and `createClient` helper,
test resources and custom decoding coverage. Do not add branch dependencies; live tests
read MISTRAL_API_KEY from ProcessInfo rather than UsefulThings or .env.

Use exact scheme credentials: `ApiKey` for regular bearer authentication,
`AdminApiKey` for administration, `DashboardUserContextAuth` for the dashboard
`x-api-key` header. Multiple bearer schemes make `.bearer(...)` ambiguous.

URLSession example (default trait; import `MistralAPI`):

```swift
let client = Client.urlSession(
    serverURL: URL(string: "https://api.mistral.ai")!,
    authentication: .credentials(["ApiKey": .init("YOUR_API_KEY")])
)
```

AsyncHTTPClient example (enable the `AsyncHTTPClient` trait; import `MistralAPI`):

```swift
let client = Client.asyncHTTPClient(
    serverURL: URL(string: "https://api.mistral.ai")!,
    authentication: .credentials(["ApiKey": .init("YOUR_API_KEY")])
)
```

Both factories preserve `.iso8601WithFractionalSeconds` runtime date defaults and
forward explicit configuration overrides. AsyncHTTPClient defaults to one hour;
`createClient(apiKey:timeout:)` keeps its timeout override. If HTTP date decoding
fails, check the actual timestamp and runtime configuration. Direct `Client(...)`
initialization bypasses factory defaults; standalone JSONDecoder needs its own
strategy. The currently filtered transcription models have no date properties.

Verify with `swift build` and `make test-offline`. Do not run unfiltered tests
without authorization: `MistralAPITests` sends live audio requests when a nonempty
`MISTRAL_API_KEY` is present in the process environment; otherwise its suite is skipped.
Offline fixture suites are separate to avoid live network requests.
Check dependency tools-version headers after resolution; the current dependency
set requires Swift 6.2+, verified with Swift 6.4. Update generated files only by
regenerating, then repeat build and explicitly selected offline suites.
