# navigator.clearAppBadge()

> Removes the badge from the app's taskbar button or Dock icon.

Source: https://skathi.land/window-api/clear-app-badge/

- Kind: Method (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/clearAppBadge

## Syntax

```ts
navigator.clearAppBadge(): Promise<void>
```

Returns: A promise that resolves once the badge is removed.

## Behavior

- The same as `navigator.setAppBadge(0)`.

## Examples

### Clear the badge when the user comes back

```ts
addEventListener("focus", () => {
  if ("clearAppBadge" in navigator) void navigator.clearAppBadge();
});
```

## Limitations

- On Linux, `navigator.clearAppBadge` is `undefined`.

## Related

- [navigator.setAppBadge()](set-app-badge.md)
- [focus](event-focus.md)
