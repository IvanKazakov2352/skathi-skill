# appShell.showItemInFolder()

> Opens the folder that contains a file in the file manager, with the file selected.

Source: https://skathi.land/app-api/shell-show-item-in-folder/

- Kind: Method (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.9.0, Linux: supported since 0.2.0
- New in 0.9: macOS support arrived in 0.9.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appShell.showItemInFolder(path: string): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | `string` | An absolute path to a file or folder. |

Returns: A promise that resolves once the file manager has been asked.

## Behavior

- On Windows, Explorer opens the parent folder with the item selected; a drive root opens itself.
- On macOS, Finder opens a window on the parent folder with the item selected, and comes to the front.
- On Linux, the file manager is asked over D-Bus (`org.freedesktop.FileManager1`) to select the item. Without one that answers, the parent folder opens with `xdg-open`, nothing selected.

## Examples

### Reveal a download

```ts
import { appShell } from "skathi:app";

export function reveal(path: string): void {
  appShell.showItemInFolder(path).catch((error) => console.warn("Cannot show", path, error));
}
```

## Edge cases

- The path must be absolute; a relative path, an empty one, a NUL or a Windows alternate data stream (`file.txt:stream`) rejects with a `TypeError`. A path that does not exist rejects with `NotFoundError` (`ENOENT`).

## Limitations

- On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`.

## Related

- [appShell.openPath()](shell-open-path.md)
- [appShell.trashItem()](shell-trash-item.md)
