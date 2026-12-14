# navigator.setAppBadge

> Shows a badge on the app's icon.

Source: https://skathi.land/web-platform/navigator-set-app-badge/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/setAppBadge

## Syntax

```ts
navigator.setAppBadge(contents?: number): Promise<void>
```

## Behavior

- Windows: a badge on the taskbar button; macOS: the Dock icon's badge.

## Examples

### Show the unread count on the app icon

```ts
import { watch } from "vue";

watch(unreadCount, (n) => {
  if (n > 0) navigator.setAppBadge(n);
  else navigator.clearAppBadge();
});
```

### Flag that something needs attention

Without a count the badge is a dot.

```ts
function onMention() {
  if (document.hidden) {
    navigator.setAppBadge();
  }
}
```

## Edge cases

- Counts above 99 show as `99+`, and fractions are truncated.
- `0` clears the badge.
- A negative, `NaN` or infinite count rejects with a `TypeError`.

## Related

- [navigator.clearAppBadge](navigator-clear-app-badge.md)
