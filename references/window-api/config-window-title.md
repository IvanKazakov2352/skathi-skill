# window.title

> Sets the main window's title when the app starts.

Source: https://skathi.land/window-api/config-window-title/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "title": string } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `title` (optional) | `string` | The OS caption and the initial `document.title`. Default: ``"Skathi"``. |

## Behavior

- It also names the app in permission and crash dialogs, and is the default `productName`.
- Change it at run time with `appWindow.title` or `document.title`.

## Examples

### Name the window

```ts
{
  "window": { "title": "Ledger" }
}
```

## Related

- [appWindow.title](title.md)
- [document.title](document-title.md)
- [window.titleBarFallback](config-window-title-bar-fallback.md)
