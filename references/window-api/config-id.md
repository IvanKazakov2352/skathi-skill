# id

> The app's launch identity, which also ties the window to its Linux desktop entry.

Source: https://skathi.land/window-api/config-id/

- Kind: Config option (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "id": string }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` (optional) | `string` | Reverse-DNS, such as `"com.example.notes"`. Default: ``name``. |

## Behavior

- It names the single-instance lock and the URL scheme registration.
- On Linux, it is also the Wayland app id and the X11 class of the main window, which the desktop matches to the `.desktop` entry for the icon and the dock slot.

## Examples

### Give the app a stable identity

```ts
{
  "name": "notes",
  "id": "com.example.notes",
  "singleInstance": true
}
```

## Edge cases

- Pop-outs get no app id on Linux, so the desktop may group them apart from the main window.

## Limitations

- On Windows and macOS, it is only the launch identity; the window does not carry it.

## Related

- [singleInstance](config-single-instance.md)
- [windows.icon](config-windows-icon.md)
