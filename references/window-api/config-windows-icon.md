# windows.icon

> Sets the icon of the Windows exe, which is also the window, taskbar and Alt+Tab icon.

Source: https://skathi.land/window-api/config-windows-icon/

- Kind: Config option (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "windows": { "icon": string } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `icon` (optional) | `string` | An `.ico` or a square `.png`, relative to the app root. |

## Behavior

- It is stamped into the exe by `sk build`; it cannot change at run time.
- It is also the macOS app icon unless `macos.icon` is set.

## Examples

### One icon for Windows and macOS

A 1024 px PNG stays sharp in the Dock and Finder.

```ts
{
  "name": "notes",
  "windows": { "icon": "assets/icon.png" }
}
```

## Limitations

- On Linux, the window's icon comes from the `.desktop` entry that matches the app's `id`.

## Related

- [macos.icon](config-macos-icon.md)
- [id](config-id.md)
