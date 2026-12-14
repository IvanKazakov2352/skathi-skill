# Async Clipboard

> Reads and writes the system clipboard asynchronously.

Source: https://skathi.land/web-platform/async-clipboard/

- Kind: API (System integration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Clipboard

## Examples

### Copy a share link

```vue
<script setup lang="ts">
import { ref } from "vue";

const props = defineProps<{ link: string }>();
const copied = ref(false);

async function copy() {
  await navigator.clipboard.writeText(props.link);
  copied.value = true;
  setTimeout(() => (copied.value = false), 1500);
}
</script>

<template>
  <button @click="copy">{{ copied ? "Copied" : "Copy link" }}</button>
</template>
```

### Copy a chart as an image, with a text fallback

Item writes work on Windows and macOS. On Linux `write()` rejects and the text fallback runs.

```ts
async function copyChart(canvas: HTMLCanvasElement, summary: string) {
  const png = await new Promise<Blob>((resolve) => canvas.toBlob((b) => resolve(b!), "image/png"));
  try {
    await navigator.clipboard.write([
      new ClipboardItem({ "image/png": png, "text/plain": new Blob([summary], { type: "text/plain" }) }),
    ]);
  } catch {
    await navigator.clipboard.writeText(summary);
  }
}
```

## Edge cases

- No user gesture or window focus is needed, for reading or for writing.
- `write()` takes one `ClipboardItem`; more rejects with `NotAllowedError`. A type the platform cannot write, such as `image/svg+xml`, rejects with `NotAllowedError` naming it.
- `image/png` data that is not a PNG rejects with `DataError`, and `read()` on an empty clipboard rejects with `DataError`.
- `document.execCommand("copy")` does nothing and returns `false`.

## Limitations

- Windows and macOS write and read `ClipboardItem`s (`text/plain`, `text/html`, `image/png`). On Linux every `write()` rejects with `NotAllowedError` and `read()` returns only `text/plain`, while `writeText` and `readText` work.
