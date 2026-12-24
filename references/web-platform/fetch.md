# fetch

> Makes an HTTP request and returns a promise for its response.

Source: https://skathi.land/web-platform/fetch/

- Kind: Function (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/fetch

## Syntax

```ts
fetch(input: string | URL, init?: RequestInit): Promise<Response>
```

## Behavior

- HTTP/1.1 and HTTP/2, with an HTTP cache and a cookie jar.
- Resolves when the headers arrive. `res.body` reads from the network as fast as you take it.

## Examples

### Load JSON from your API and handle HTTP errors

```ts
async function loadProjects(token: string) {
  const res = await fetch("https://api.example.com/v1/projects", {
    headers: { Authorization: "Bearer " + token },
    credentials: "include",
    signal: AbortSignal.timeout(10_000),
  });
  if (!res.ok) throw new Error("Projects request failed: " + res.status);
  return res.json();
}
```

### Read a file bundled with the app

A path without a scheme reads from the app's own files, in development and in a packaged build.

```ts
const res = await fetch("assets/changelog.md");
if (res.status === 404) {
  console.warn("changelog.md is not in this build");
} else {
  changelog.value = await res.text();
}
```

### Cancel a search request when the query changes

```vue
<script setup lang="ts">
import { ref, watch } from "vue";

const query = ref("");
const results = ref<string[]>([]);
let pending: AbortController | null = null;

watch(query, async (q) => {
  pending?.abort();
  pending = new AbortController();
  try {
    const res = await fetch("https://api.example.com/search?q=" + encodeURIComponent(q), { signal: pending.signal });
    results.value = await res.json();
  } catch (e) {
    if ((e as DOMException).name !== "AbortError") throw e;
  }
});
</script>

<template>
  <input v-model="query" placeholder="Search" />
  <ul><li v-for="r in results" :key="r">{{ r }}</li></ul>
</template>
```

## Edge cases

- Network requests connect directly in the app and in isolates. System proxy settings and the `HTTP_PROXY`, `HTTPS_PROXY` and `ALL_PROXY` environment variables have no effect.
- An HTTP error status such as `404` or `503` resolves with `ok: false`. Only a request that fails rejects, with a `TypeError` whose message starts with `Failed to fetch`.
- A relative path that is not in the app's package resolves with status `404` and logs an advisory. It never falls through to the working directory.
- Cookies are sent and stored only with `credentials: "include"`. The default, `same-origin`, sends none to any network URL, because the app's origin (`app://redjs`) is opaque. `Set-Cookie` never appears in `res.headers`.
- `redirect: "manual"`, `mode: "no-cors"`, `integrity` and the methods `CONNECT`, `TRACE` and `TRACK` reject with a `TypeError` that names the option.
- A connect that takes over 15 seconds, or a request on which no byte moves for 60 seconds, rejects even without a `signal`. An aborted request rejects with `signal.reason`: an `AbortError`, or a `TimeoutError` from `AbortSignal.timeout`.
- The 60 seconds apply to a body too when it has a `Content-Length` or you read it whole with `text()`, `json()` and the like. A body without a length that you read from `res.body` may be silent for as long as the server likes, as event streams are.
- Aborting after `fetch` has resolved fails the body with `signal.reason` and closes the connection.

## Limitations

- A `ReadableStream` body is refused with a `TypeError` by `fetch` and `new Request()`. Collect the chunks into a `Blob` and send that.

## Types

### RequestInit

```ts
type RequestInit = Record<string, unknown>;
```

## Related

- [Request](request.md)
- [Response](response.md)
- [Headers](headers.md)
- [XMLHttpRequest](xml-http-request.md)
- [AbortController](abort-controller.md)
