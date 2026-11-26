# appShell.trashItem()

> Moves a file or folder to the Recycle Bin or the trash. It never deletes permanently.

Source: https://skathi.land/app-api/shell-trash-item/

- Kind: Method (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.9.0, Linux: supported since 0.2.0
- New in 0.9: macOS support arrived in 0.9.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appShell.trashItem(path: string): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | `string` | An absolute path to a file or folder. |

Returns: A promise that resolves once the item is in the trash.

## Behavior

- On Windows, the move shows no dialog and can be undone from Explorer like any other delete.
- On macOS, the item moves to the Trash of its volume, as Finder's Move to Trash does, without a dialog.
- On Linux, it runs `gio trash`.

## Examples

### Delete an attachment with a way back

```ts
import type { AppDesktopError } from "@skathi-native/runtime";
import { appShell } from "skathi:app";

export async function removeAttachment(path: string): Promise<"trashed" | "kept"> {
  try {
    await appShell.trashItem(path);
    return "trashed";
  } catch (e) {
    if ((e as AppDesktopError).code === "ENOTRASH") console.warn("This drive has no Recycle Bin; nothing was deleted.");
    return "kept";
  }
}
```

## Edge cases

- On Windows, a drive without a Recycle Bin, or an item too large for it, rejects with an `Error` named `InvalidStateError` and `code: "ENOTRASH"`; nothing is deleted. On macOS, so does a volume without a Trash, such as a read-only one.
- A file another program holds open rejects with `NoModificationAllowedError` (`EBUSY`) on Windows.
- The path must be absolute; a relative path, an empty one, a NUL or a Windows alternate data stream (`file.txt:stream`) rejects with a `TypeError`. A path that does not exist rejects with `NotFoundError` (`ENOENT`).

## Limitations

- On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`.

## Related

- [appShell.showItemInFolder()](shell-show-item-in-folder.md)
- [AppDesktopError](app-desktop-error.md)
