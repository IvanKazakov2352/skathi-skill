# appStorage.encrypted

> Whether `localStorage` is written encrypted at rest.

Source: https://skathi.land/app-api/storage-encrypted/

- Kind: Property (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appStorage.encrypted: boolean
```

## Behavior

- Encryption is sticky: a folder that already holds an encrypted area stays encrypted until `setStorageFolder(path, { encrypted: false })` asks for plaintext. It reads `true` once such a folder has been loaded.
- The HTTP cache follows the same setting, and so does IndexedDB when it is set before IndexedDB's first use.

## Examples

### A privacy setting

Turning it off rewrites `localStorage` as plaintext. IndexedDB keeps the format it started with until the next launch.

```ts
import { appStorage } from "skathi:app";

export function setEncrypted(on: boolean): boolean {
  if (appStorage.encrypted !== on) appStorage.setStorageFolder(appStorage.folder, { encrypted: on });
  return appStorage.encrypted;
}
```

## Limitations

- Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs.

## Related

- [appStorage.setStorageFolder()](storage-set-storage-folder.md)
- [appStorage.info()](storage-info.md)
