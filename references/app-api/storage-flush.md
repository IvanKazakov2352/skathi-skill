# appStorage.flush()

> Writes a pending `localStorage` change to disk now instead of at the end of the frame.

Source: https://skathi.land/app-api/storage-flush/

- Kind: Method (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appStorage.flush(): boolean
```

Returns: `true` when it wrote, `false` when nothing was pending.

## Behavior

- Quitting writes the last change by itself; call it when another process is about to read the file, or before something that may end the process abruptly.

## Examples

### Save before handing off to an updater

```ts
import { appShell, appStorage } from "skathi:app";

export async function runInstaller(path: string): Promise<void> {
  localStorage.setItem("lastVersionPrompt", new Date().toISOString());
  appStorage.flush();
  await appShell.openPath(path, { allowExecutable: true });
}
```

## Edge cases

- A write that fails throws a `TypeError` starting with `appStorage.flush:`, and the change stays pending.

## Related

- [appStorage.info()](storage-info.md)
- [appStorage](app-storage.md)
