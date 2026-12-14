# localStorage

> Key-value string storage that persists across sessions.

Source: https://skathi.land/web-platform/local-storage/

- Kind: Property (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/localStorage

## Syntax

```ts
localStorage: Storage
```

## Behavior

- `localStorage` can be encrypted (`appStorage`).

## Examples

### Remember the sidebar width between launches

```vue
<script setup lang="ts">
import { ref, watch } from "vue";

const KEY = "layout.sidebarWidth";
const width = ref(Number(localStorage.getItem(KEY)) || 240);

watch(width, (px) => localStorage.setItem(KEY, String(px)));
</script>

<template>
  <aside class="sidebar" :style="{ width: width + 'px' }">
    <input v-model.number="width" type="range" min="160" max="480" />
  </aside>
</template>
```

### Save settings as JSON and handle a full store

A refused write leaves the previous value in place.

```ts
export function saveSettings(settings: Record<string, unknown>): boolean {
  try {
    localStorage.setItem("settings", JSON.stringify(settings));
    return true;
  } catch (e) {
    if (e instanceof DOMException && e.name === "QuotaExceededError") return false;
    throw e;
  }
}

export const loadSettings = (): Record<string, unknown> => JSON.parse(localStorage.getItem("settings") ?? "{}");
```

## Edge cases

- Keys and values are converted to strings: an object is stored as `"[object Object]"`, and `setItem("key")` with no value stores `"undefined"`.
- The quota is 5 MiB, counting every key and value at two bytes per UTF-16 code unit. A write past it throws a `QuotaExceededError` (`code` `22`) and stores nothing.
- The `storage` event never fires: there is no second tab to hear a change. Adding a listener for it logs an advisory once.
- Changes reach the disk at most once per frame and once more when the app quits; `appStorage.flush()` writes the pending change at once.
- Two running instances that share one storage folder do not see each other's writes, and the last one to write wins. Give a second instance its own folder with `SK_APP_NAME`.

## Related

- [sessionStorage](session-storage.md)
- [IndexedDB](indexed-db.md)
