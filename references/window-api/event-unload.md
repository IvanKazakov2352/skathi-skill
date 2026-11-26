# unload

> The legacy page-unload event; the listener is accepted and never called.

Source: https://skathi.land/window-api/event-unload/

- Kind: Event (Window events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/unload_event

## Syntax

```ts
addEventListener("unload", (event: Event) => void)
```

## Behavior

- Browsers are removing the event as well.

## Instead

Listen to `pagehide`, or to `visibilitychange` for a window that goes to the background.

## Related

- [pagehide](event-pagehide.md)
- [visibilitychange](event-visibilitychange.md)
