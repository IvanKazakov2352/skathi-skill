# navigator.share

> Shares text, URLs or files through the system's share mechanism.

Source: https://skathi.land/web-platform/navigator-share/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/share

## Behavior

- The system share sheet; text, URLs and files.

## Examples

### Share a link, or copy it if the user cancels

```vue
<script setup lang="ts">
const props = defineProps<{ title: string; url: string }>();

async function share() {
  try {
    await navigator.share({ title: props.title, url: props.url });
  } catch (e) {
    if ((e as DOMException).name !== "AbortError") await navigator.clipboard.writeText(props.url);
  }
}
</script>

<template>
  <button @click="share">Share</button>
</template>
```

## Edge cases

- It needs a user activation: outside one it rejects with `NotAllowedError`.
- Closing the share sheet rejects with `AbortError`.
- A second call while the sheet is open rejects with `InvalidStateError`.
- A relative `url` is resolved against `location.href`. An empty object rejects with a `TypeError`.

## Related

- [navigator.canShare](navigator-can-share.md)
