# navigator.storage

> The storage manager: quota, usage and persistence of the app's storage.

Source: https://skathi.land/web-platform/navigator-storage/

- Kind: Property (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/storage

## Syntax

```ts
navigator.storage: StorageManager
```

## Examples

### Show how much space the app's data uses

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const used = ref("");

onMounted(async () => {
  const { usage = 0, quota = 0 } = await navigator.storage.estimate();
  used.value = (usage / 2 ** 20).toFixed(1) + " MB of " + (quota / 2 ** 30).toFixed(0) + " GB";
});
</script>

<template>
  <p class="storage-usage">Local data: {{ used }}</p>
</template>
```

## Edge cases

- `usage` counts the IndexedDB databases, not `localStorage`.
- `quota` is the smaller of 60% of the disk that holds the storage folder and the space used plus the space free; 1 GiB if the disk cannot be asked.
- `persist()` and `persisted()` both resolve `true`: the runtime never evicts the app's data.
- There is no `getDirectory()`: the origin private file system is not available.

## Related

- [IndexedDB](indexed-db.md)
