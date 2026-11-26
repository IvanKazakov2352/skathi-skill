# fullscreenerror

> The event for a refused fullscreen request; it never fires.

Source: https://skathi.land/window-api/event-fullscreenerror/

- Kind: Event (Window events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Element/fullscreenerror_event

## Syntax

```ts
document.addEventListener("fullscreenerror", (event: Event) => void)
```

## Instead

Catch the rejection of the promise that `requestFullscreen()` returns.

## Related

- [Element.requestFullscreen()](request-fullscreen.md)
