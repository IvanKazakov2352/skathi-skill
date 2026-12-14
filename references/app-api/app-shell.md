# appShell

> Opens URLs and files with their default app, reveals a file in the file manager, and moves files to the trash.

Source: https://skathi.land/app-api/app-shell/

- Kind: Property (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.9.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appShell } from "skathi:app";

appShell.openExternal(url: string): Promise<void>
appShell.openPath(path: string, options?: { allowExecutable?: boolean }): Promise<void>
appShell.showItemInFolder(path: string): Promise<void>
appShell.trashItem(path: string): Promise<void>
```

## Behavior

- Like Electron's `shell`, with two safer defaults: `openPath()` refuses programs and scripts unless asked, and `openExternal()` refuses `file:` URLs, so a URL is never a way around that check.
- Every call returns a promise and never throws: a bad argument rejects with a `TypeError`, an OS failure with an [AppDesktopError](app-desktop-error.md).
- The OS work runs on a thread of its own, one call after another, so the UI never waits on the shell or the disk.
- With the environment variable `SK_SHELL=record`, calls are checked as usual and then resolve without reaching the OS, each writing a `[shell] <call> <target>` line to stderr in every build (and to the devtools log where devtools are built in). Use it in tests.
- Links in content (`<a href>`, `window.open`) open only `http`, `https` and `mailto`; `appShell.openExternal()` is the way to open another scheme the app trusts.
- On macOS, the calls go to `NSWorkspace` and `NSFileManager`: Launch Services picks the app, Finder reveals, and the item moves to the Trash of its volume.

## Examples

### Open the log folder from a Help menu

```ts
import { appShell, appStorage } from "skathi:app";

export async function openLogs(): Promise<void> {
  try {
    await appShell.openPath(appStorage.getUserFolder("LOCALAPPDATA", "Notes/logs"));
  } catch (error) {
    console.warn("Could not open the logs:", error);
  }
}
```

## Limitations

- On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`.

## Related

- [appShell.openExternal()](shell-open-external.md)
- [appShell.openPath()](shell-open-path.md)
- [appShell.showItemInFolder()](shell-show-item-in-folder.md)
- [appShell.trashItem()](shell-trash-item.md)
- [AppDesktopError](app-desktop-error.md)
