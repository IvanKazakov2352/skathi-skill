# <a download>

> A link that downloads its target instead of navigating to it.

Source: https://skathi.land/web-platform/a-download/

- Kind: Element (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/a

## Behavior

- Native pickers.

## Examples

### Export a table as a CSV file

The link never joins the tree, and revoking the URL right after `click()` is safe.

```ts
export function downloadCsv(rows: string[][], name = "report.csv") {
  const blob = new Blob([rows.map((r) => r.join(",")).join("\n")], { type: "text/csv" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = name;
  link.click();
  URL.revokeObjectURL(url);
}
```

### Offer a generated file as a link

```vue
<script setup lang="ts">
import { ref, watchEffect } from "vue";

const props = defineProps<{ notes: string }>();
const url = ref("");

watchEffect((onCleanup) => {
  const current = URL.createObjectURL(new Blob([props.notes], { type: "text/plain" }));
  url.value = current;
  onCleanup(() => URL.revokeObjectURL(current));
});
</script>

<template>
  <a :href="url" download="meeting-notes.txt">Save notes</a>
</template>
```

## Edge cases

- The file is saved through a Save As dialog that starts in the Downloads folder with the `download` name filled in. Chromium saves to Downloads without asking.
- Only `blob:` and `data:` URLs are saved. An `https:` link with `download` opens in the system browser instead.
- The URL is read at the click, so `URL.revokeObjectURL` right after `click()` still saves the file.

## Related

- [<input type=file>](input-type-file.md)
