# appStorage.folder

> The absolute path of the folder `localStorage` writes to now.

Source: https://skathi.land/app-api/storage-folder/

- Kind: Property (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appStorage.folder: string
```

## Behavior

- Before any `setStorageFolder()` call, it is the default folder, also when nothing has been written yet and the folder does not exist.
- After `setStorageFolder()`, it is the canonical path that call returned.

## Examples

### Show where the data lives

```vue
<script setup lang="ts">
import { appShell, appStorage } from "skathi:app";
</script>

<template>
  <p>
    Data folder: <code>{{ appStorage.folder }}</code>
    <button @click="appShell.openPath(appStorage.folder)">Open</button>
  </p>
</template>
```

## Related

- [appStorage.encrypted](storage-encrypted.md)
- [appStorage.setStorageFolder()](storage-set-storage-folder.md)
- [appStorage.info()](storage-info.md)
