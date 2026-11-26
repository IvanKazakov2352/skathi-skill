# appStorage.setStorageFolder()

> Moves `localStorage` (and IndexedDB, before its first use) to another folder, and turns encryption at rest on or off.

Source: https://skathi.land/app-api/storage-set-storage-folder/

- Kind: Method (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appStorage.setStorageFolder(path: string, options?: { encrypted?: boolean }): string
```

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | `string` | The folder. It is created when missing; a relative path is taken from the working directory. |
| `options.encrypted` (optional) | `boolean` | `true` encrypts, `false` writes plaintext. Left out, the current format is kept. |

Returns: The canonical absolute path of the folder.

## Behavior

- If `localStorage` has been used, its current contents are written to the new folder at once, and the old folder's file is left where it was. If not, the new folder's own data loads on first use.
- Changing only the encryption in the same folder rewrites the area in the new format and deletes the old file.
- Without `encrypted`, a folder that already holds an encrypted area stays encrypted: a folder change never decrypts silently.
- IndexedDB takes its folder and encryption at its first use and keeps them for the run, so call this before the first `indexedDB` call.
- The HTTP cache follows `encrypted` but stays in its own folder.

## Examples

### Keep the data in the folder the app was started from

```ts
import { appLaunch, appStorage } from "skathi:app";

if (appLaunch.argv.includes("--portable")) {
  appStorage.setStorageFolder(`${appLaunch.cwd}/data`);
}
```

## Edge cases

- An empty path, a folder that cannot be created, or a write that fails throws a `TypeError` starting with `appStorage.setStorageFolder:`.
- `{ encrypted: true }` on a platform with no key store throws instead of writing plaintext. A key store that is locked or refuses access is an error for the rest of the run; Skathi never makes a new key that would orphan the data sealed with the old one.

## Limitations

- Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs.

## Related

- [appStorage.folder](storage-folder.md)
- [appStorage.encrypted](storage-encrypted.md)
- [appStorage.info()](storage-info.md)
