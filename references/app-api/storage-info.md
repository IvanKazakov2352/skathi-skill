# appStorage.info()

> Describes the storage on disk: folder, file, size, encryption provider, IndexedDB and cookie jar state, and the last error.

Source: https://skathi.land/app-api/storage-info/

- Kind: Method (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appStorage.info(): StorageInfo

interface StorageInfo {
  folder: string;
  file: string; // localStorage.json or localStorage.sealed
  encrypted: boolean;
  bytes: number; // size of the file on disk
  loaded: boolean; // localStorage has been read
  pending: boolean; // a write is waiting
  provider: string; // the key store's name, "" without one
  kinds: string[];
  error: string | null;
  indexedDB: IndexedDbInfo | null;
  cookies?: CookieJarInfo;
}
```

Returns: A fresh object on each call.

## Behavior

- `error` is the last read or write failure of `localStorage`, cleared by the next successful write. An unreadable file starts an empty area and says why here.
- `indexedDB.mode` is `null` until the first `indexedDB` call, then one of `plaintext`, `encrypted`, `decrypting` or `refused`; `indexedDB` is `null` in a build without on-disk IndexedDB.
- `cookies` describes the cookie jar, which is always sealed and never stores session cookies.

## Examples

### A diagnostics panel

```vue
<script setup lang="ts">
import { ref } from "vue";
import { appStorage } from "skathi:app";

const info = ref(appStorage.info());
</script>

<template>
  <dl>
    <dt>File</dt>
    <dd>{{ info.file }} ({{ info.bytes }} bytes{{ info.encrypted ? ", " + info.provider : "" }})</dd>
    <dt>IndexedDB</dt>
    <dd>{{ info.indexedDB?.mode ?? "not used yet" }}</dd>
    <dd v-if="info.error" class="error">{{ info.error }}</dd>
  </dl>
  <button @click="info = appStorage.info()">Refresh</button>
</template>
```

## Related

- [appStorage](app-storage.md)
- [appStorage.flush()](storage-flush.md)
