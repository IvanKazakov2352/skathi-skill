# appFiles

> Returns the disk path of a dropped or picked `File`, a directory entry or a file system handle.

Source: https://skathi.land/app-api/app-files/

- Kind: Property (Files)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appFiles } from "skathi:app";

appFiles.getPathForFile(fileOrEntryOrHandle: File | FileSystemEntry | FileSystemHandle): string | null
```

Returns: The absolute path on disk, or `null` when the object has none.

## Behavior

- A `File` from a drop or a file picker, an entry from `webkitGetAsEntry()` and a handle the user granted all carry their path. See [Drop files into a window](../guides/file-drop.md).
- Like Electron's `webUtils.getPathForFile()`.

## Examples

### Paths of dropped files

```ts
import { appFiles } from "skathi:app";

addEventListener("drop", (event) => {
  for (const file of event.dataTransfer?.files ?? []) {
    console.log(appFiles.getPathForFile(file));
  }
});
```

## Edge cases

- A `File` made in script (`new File(...)`), the root of a virtual file system and a handle that was not granted give `null`.

## Related

- [appShell](app-shell.md)
- [appStorage.getUserFolder()](storage-get-user-folder.md)
