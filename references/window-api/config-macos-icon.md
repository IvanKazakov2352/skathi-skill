# macos.icon

> Sets the macOS app bundle's icon, shown in the Dock and Finder.

Source: https://skathi.land/window-api/config-macos-icon/

- Kind: Config option (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "macos": { "icon": string } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `icon` (optional) | `string` | A square `.png` or an `.icns`, relative to the app root. Default: ``windows.icon``. |

## Behavior

- It is written into the `.app` bundle at build time.

## Examples

### A macOS-specific icon

```ts
{
  "windows": { "icon": "assets/icon.ico" },
  "macos": { "icon": "assets/icon-mac.png" }
}
```

## Limitations

- It applies to macOS only; Windows uses `windows.icon`.

## Related

- [windows.icon](config-windows-icon.md)
