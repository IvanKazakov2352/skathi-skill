# appStorage.getUserFolder()

> Returns the absolute path of one of the user's standard folders, optionally with a subfolder joined.

Source: https://skathi.land/app-api/storage-get-user-folder/

- Kind: Method (Storage)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appStorage.getUserFolder(kind: string, subfolder?: string): string

readonly appStorage.kinds: string[] // ["APPDATA", "LOCALAPPDATA", "TEMP", "DOCUMENTS", "HOME"]
```

| Parameter | Type | Description |
| --- | --- | --- |
| `kind` | `string` | One of `appStorage.kinds`: `APPDATA`, `LOCALAPPDATA`, `TEMP`, `DOCUMENTS` or `HOME`. Case does not matter. |
| `subfolder` (optional) | `string` | A relative path joined to it; `/` and `\` both separate. |

Returns: The path. It creates nothing and does not check that it exists.

## Behavior

- On Windows the paths come from the shell's known folders, not from environment variables.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `APPDATA` | Supported | 0.2.0 | Windows: the roaming `AppData\Roaming`. macOS: `~/Library/Application Support`. Linux: `$XDG_DATA_HOME` or `~/.local/share`. |
| `LOCALAPPDATA` | Supported | 0.2.0 | Windows: `AppData\Local`, never synced. macOS and Linux: the same folder as `APPDATA`. |
| `TEMP` | Supported | 0.2.0 | The temporary folder. |
| `DOCUMENTS` | Supported | 0.2.0 | Windows: the Documents known folder, also when redirected. macOS and Linux: `~/Documents`. |
| `HOME` | Supported | 0.2.0 | The user's profile or home folder. |

## Examples

### Export into Documents

```ts
import { appShell, appStorage } from "skathi:app";

export async function revealExport(fileName: string): Promise<void> {
  const folder = appStorage.getUserFolder("DOCUMENTS", "Notes exports");
  await appShell.showItemInFolder(`${folder}/${fileName}`);
}
```

## Edge cases

- An unknown kind (`ROAMING`, `APP_DATA`) throws a `TypeError` that lists the valid ones.
- A subfolder with `..`, a drive or stream name (`C:`, `a:b`), or nothing but separators throws a `TypeError`: it names a place under the known folder, never a path elsewhere.

## Related

- [appStorage.folder](storage-folder.md)
- [appShell.openPath()](shell-open-path.md)
