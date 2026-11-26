# appStorage

> Where `localStorage` and IndexedDB keep their data, whether it is encrypted at rest, and the user's standard folders.

Source: https://skathi.land/app-api/app-storage/

- Kind: Property (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appStorage } from "skathi:app";

readonly appStorage.folder: string
readonly appStorage.encrypted: boolean
readonly appStorage.kinds: string[]
appStorage.getUserFolder(kind: string, subfolder?: string): string
appStorage.setStorageFolder(path: string, options?: { encrypted?: boolean }): string
appStorage.info(): StorageInfo
appStorage.flush(): boolean
```

## Behavior

- `localStorage` persists to one file in the storage folder, `localStorage.json`, or `localStorage.sealed` when encrypted. IndexedDB keeps its databases in the `indexeddb` folder beside it.
- The default folder is `<app name>/storage` under the local app data folder: `%LOCALAPPDATA%` on Windows, `~/Library/Application Support` on macOS, `$XDG_DATA_HOME` or `~/.local/share` on Linux. The name is `SK_APP_NAME` when set, else the `name` in `sk.config.json`, else the app's folder or executable name, with characters other than letters, digits, `-`, `_` and `.` turned into `-`.
- Every call is synchronous and does no waiting on the network.
- Writes are coalesced to at most one per frame, and the last one is written when the app quits. A failed write is retried at most once a second.
- A program that embeds Skathi can choose the folder and the encryption before the app starts (`sk_app::embed::Builder::data_dir` and `storage_encrypted`).

## Examples

### Encrypt the app's data from the first run

In the entry module, before anything reads `localStorage` or opens IndexedDB. An existing plaintext area is migrated in place.

```ts
import { createApp } from "@skathi-native/runtime";
import { appStorage } from "skathi:app";
import App from "./App.vue";

if (!appStorage.encrypted) appStorage.setStorageFolder(appStorage.folder, { encrypted: true });

createApp(App).mount();
```

## Edge cases

- Two processes on one folder are last-writer-wins. Give concurrent development copies different `SK_APP_NAME` values.

## Limitations

- Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs.

## Related

- [appStorage.setStorageFolder()](storage-set-storage-folder.md)
- [appStorage.getUserFolder()](storage-get-user-folder.md)
- [appStorage.info()](storage-info.md)
- [appStorage.flush()](storage-flush.md)
