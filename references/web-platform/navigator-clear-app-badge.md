# navigator.clearAppBadge

> Removes the badge from the app's icon.

Source: https://skathi.land/web-platform/navigator-clear-app-badge/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/clearAppBadge

## Syntax

```ts
navigator.clearAppBadge(): Promise<void>
```

## Behavior

- Windows: a badge on the taskbar button; macOS: the Dock icon's badge.

## Examples

### Clear the badge when the window gets focus

```ts
window.addEventListener("focus", () => {
  if (unreadCount.value === 0) {
    navigator.clearAppBadge();
  }
});
```

## Edge cases

- It does what `setAppBadge(0)` does, and resolves even when no badge is shown.

## Related

- [navigator.setAppBadge](navigator-set-app-badge.md)
