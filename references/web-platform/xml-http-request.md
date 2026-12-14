# XMLHttpRequest

> Makes an HTTP request with the older event-based API.

Source: https://skathi.land/web-platform/xml-http-request/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/XMLHttpRequest
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/xhr.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `open`, `setRequestHeader`, `send`, `abort`, `getResponseHeader`, `getAllResponseHeaders`, `overrideMimeType` |
| Read-only properties | `readyState`, `upload`, `status`, `statusText`, `responseURL`, `response`, `responseText`, `responseXML` |
| Writable properties | `timeout`, `withCredentials`, `responseType`, `onreadystatechange` |

## Behavior

- With upload and download progress.

## Examples

### Show upload progress for a large file

```vue
<script setup lang="ts">
import { ref } from "vue";

const percent = ref(0);

function upload(e: Event) {
  const file = (e.target as HTMLInputElement).files![0];
  const xhr = new XMLHttpRequest();
  xhr.open("PUT", "https://storage.example.com/uploads/" + encodeURIComponent(file.name));
  xhr.upload.onprogress = (p) => (percent.value = Math.round((p.loaded / p.total) * 100));
  xhr.onload = () => console.info("Stored with ETag", xhr.getResponseHeader("ETag"));
  xhr.onerror = () => console.error("Upload failed");
  xhr.send(file);
}
</script>

<template>
  <input type="file" @change="upload" />
  <div class="bar"><div class="fill" :style="{ width: percent + '%' }" /></div>
</template>
```

### Extend the timeout while an upload keeps moving

The deadline slides forward on every progress event, so a slow but moving upload never times out.

```ts
const xhr = new XMLHttpRequest();
const startedAt = performance.now();
xhr.open("PUT", partUrl);
xhr.timeout = 10_000;
xhr.upload.onprogress = () => {
  xhr.timeout = Math.ceil(performance.now() - startedAt) + 10_000;
};
xhr.ontimeout = () => retryPart(partUrl);
xhr.send(part);
```

## Edge cases

- `open(method, url, false)` throws `InvalidAccessError`: synchronous requests are refused.
- `responseXML` is `null`, and so is `response` with `responseType = "document"`.
- Upload progress is reported every 64 KiB, and `upload.onprogress` fires for the last piece too, before `load` and `loadend`.
- With `timeout` at 0 the request still ends in an `error` event after 15 seconds of connecting or 60 seconds without a byte moving.
- `withCredentials = true` sends and stores cookies. Without it, no cookies go to any network URL.

## Related

- [fetch](fetch.md)
