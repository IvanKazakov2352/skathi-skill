# navigator.setAppBadge()

> Shows a number or a dot on the app's taskbar button or Dock icon.

Source: https://skathi.land/window-api/set-app-badge/

- Kind: Method (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/setAppBadge

## Syntax

```ts
navigator.setAppBadge(contents?: number): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `contents` (optional) | `number` | The count. Without it, a dot is shown. `0` clears the badge. |

Returns: A promise that resolves once the badge is set.

## Behavior

- The count is truncated to an integer. Counts above 99 show as `99+`.
- On Windows, the badge is a red overlay icon on the taskbar button. On macOS, it is the Dock tile's badge.
- See [navigator.setAppBadge](../web-platform/navigator-set-app-badge.md) in the web platform reference.

## Examples

### Show the unread count on the app icon

The check keeps the code working on Linux, where the method does not exist.

```ts
export function showUnread(count: number) {
  if (!("setAppBadge" in navigator)) return;
  void (count > 0 ? navigator.setAppBadge(count) : navigator.clearAppBadge());
}
```

## Edge cases

- A negative number, `NaN` or `Infinity` rejects with `TypeError`.
- On Windows, the badge goes on the window that owns the current call. Which window that is from a timer or a pop-out's handler is not verified.

## Limitations

- On Linux, `navigator.setAppBadge` is `undefined`.

## Related

- [navigator.clearAppBadge()](clear-app-badge.md)
- [appWindow.isMinimized()](is-minimized.md)
