# appShell.openPath()

> Opens a file with its default app, or a folder in the file manager. Programs and scripts are refused unless allowed.

Source: https://skathi.land/app-api/shell-open-path/

- Kind: Method (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.9.0, Linux: supported since 0.2.0
- New in 0.9: macOS support arrived in 0.9.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appShell.openPath(path: string, options?: { allowExecutable?: boolean }): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | `string` | An absolute path to a file or folder. |
| `options.allowExecutable` (optional) | `boolean` | Allow opening a program, installer, shortcut or script, which runs it. Default: `false`. |

Returns: A promise that resolves once the shell has accepted the file.

## Behavior

- Without `allowExecutable`, a file Windows or macOS would run rather than open is refused on every platform: `.exe`, `.msi`, `.bat`, `.cmd`, `.ps1`, `.js`, `.vbs`, `.lnk`, `.url`, `.reg`, `.jar` and about sixty more, plus every extension in `PATHEXT`; and `.app`, `.command`, `.tool`, `.terminal`, `.workflow`, `.action`, `.scpt`, `.applescript`, `.pkg`, `.mpkg`, `.prefPane`, `.saver`, `.mobileconfig`, `.webloc`, `.inetloc` and `.fileloc`. The extension is read as Windows reads it, so `report.pdf.exe.` counts as `.exe`.
- On macOS, a file whose type is a program to Launch Services is refused too: an executable file without a document extension, which Terminal would run. A symbolic link is judged by its target. Disk images (`.dmg`) open, since mounting one runs nothing.
- On Windows, the file's own folder is the working directory of the app that opens it.

## Examples

### Open a file the user just exported

```ts
import type { AppDesktopError } from "@skathi-native/runtime";
import { appShell } from "skathi:app";

export async function openExport(path: string): Promise<string | null> {
  try {
    await appShell.openPath(path);
    return null;
  } catch (e) {
    const error = e as AppDesktopError;
    if (error.code === "ENOASSOC") return "No app on this computer opens this kind of file.";
    if (error.code === "ENOENT") return "The file was moved or deleted.";
    return error.message;
  }
}
```

## Edge cases

- A refused program rejects with an `Error` named `NotAllowedError` and `code: "EEXECUTABLE"`.
- The path must be absolute; a relative path, an empty one, a NUL or a Windows alternate data stream (`file.txt:stream`) rejects with a `TypeError`. A path that does not exist rejects with `NotFoundError` (`ENOENT`).
- On Windows and macOS, a file type with no associated app rejects with `NotFoundError` (`ENOASSOC`).

## Limitations

- On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`.

## Related

- [appShell.showItemInFolder()](shell-show-item-in-folder.md)
- [appShell.openExternal()](shell-open-external.md)
- [appStorage.getUserFolder()](storage-get-user-folder.md)
- [AppDesktopError](app-desktop-error.md)
