# URL

> Parses, builds and normalizes URLs.

Source: https://skathi.land/web-platform/url/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/URL

## Examples

### Build an API URL with query parameters

```ts
const url = new URL("/v1/search", "https://api.example.com");
url.searchParams.set("q", query);
url.searchParams.set("limit", "50");
const res = await fetch(url);
```

### Validate a link the user pasted

```ts
function normalizeLink(input: string): string | null {
  if (!URL.canParse(input)) return null;
  const url = new URL(input);
  if (url.protocol !== "https:" && url.protocol !== "http:") return null;
  url.hash = "";
  return url.href;
}
```

### Preview a generated image through an object URL

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";

const preview = ref("");

function showThumbnail(blob: Blob) {
  if (preview.value) URL.revokeObjectURL(preview.value);
  preview.value = URL.createObjectURL(blob);
}
onUnmounted(() => preview.value && URL.revokeObjectURL(preview.value));
</script>

<template>
  <img v-if="preview" :src="preview" class="thumbnail" alt="" />
</template>
```

## Edge cases

- `URL.parse` is not defined. Test with `URL.canParse`, or catch the `TypeError` from `new URL`.
- Object URLs have the form `blob:app://redjs/<uuid>` and stay valid until you revoke them. A fragment is ignored when one is resolved.
- After `revokeObjectURL`, `fetch` and `createImageBitmap` reject with a `TypeError`, and an `<img>` shows a broken image with one advisory.
- `revokeObjectURL` ignores anything that is not a live `blob:` URL. `createObjectURL` with anything but a `Blob` throws a `TypeError`.

## Limitations

- `URL.parse()` is missing: check with `URL.canParse()`, then call `new URL()`.

## Related

- [URLSearchParams](url-search-params.md)
- [URLPattern](url-pattern.md)
