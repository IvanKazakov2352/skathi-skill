# AppDesktopError

> The rejection of an `appShell` call: an `Error` whose `name` says what kind of failure, with a Node-style `code` and the raw OS error.

Source: https://skathi.land/app-api/app-desktop-error/

- Kind: Interface (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
interface AppDesktopError extends Error {
  name: string; // "NotFoundError", "NotAllowedError", …
  code?: string; // "ENOENT", "EEXECUTABLE", …
  osError?: number;
}
```

## Behavior

- It is a plain `Error`, not a `DOMException`: test `error.code` or `error.name`, not `instanceof DOMException`.
- A bad argument is a `TypeError` without `code`.
- On Linux, a tool that exits with an error rejects with `OperationError` and no `code`.
- `osError` is the Win32 error code (or the HRESULT) on Windows, the `NSError` code on macOS, and the `errno` from the file check elsewhere.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ENOENT` | Supported | 0.2.0 | `NotFoundError`: the file or folder does not exist. |
| `ENOASSOC` | Supported | 0.2.0 | `NotFoundError`, Windows and macOS: no app is registered for the file type or URL scheme. |
| `EEXECUTABLE` | Supported | 0.2.0 | `NotAllowedError`: `openPath()` refused a program or script. |
| `EACCES` | Supported | 0.2.0 | `NotAllowedError`: access is denied. |
| `EBUSY` | Supported | 0.2.0 | `NoModificationAllowedError`, Windows and macOS: another program uses the file. |
| `ENOTRASH` | Supported | 0.2.0 | `InvalidStateError`, Windows and macOS: the item cannot go to the Recycle Bin or the Trash. |
| `ECANCELED` | Supported | 0.2.0 | `AbortError`, Windows and macOS: the operation was cancelled. |
| `ENOSYS` | Supported | 0.2.0 | `NotSupportedError`: not available on this platform, or a Linux tool is missing. |
| `EIO` | Supported | 0.2.0 | `InvalidStateError`: any other OS failure; the message carries the OS text. |

## Examples

### One message per failure

```ts
import type { AppDesktopError } from "@skathi-native/runtime";

export function describeShellError(e: unknown): string {
  if (e instanceof TypeError) return "That path or URL is not valid.";
  const error = e as AppDesktopError;
  switch (error.code) {
    case "ENOENT":
      return "It no longer exists.";
    case "EACCES":
      return "Access is denied.";
    case "EEXECUTABLE":
      return "Programs are not opened from here.";
    default:
      return error.message;
  }
}
```

## Related

- [appShell](app-shell.md)
- [appShell.openPath()](shell-open-path.md)
- [appShell.trashItem()](shell-trash-item.md)
