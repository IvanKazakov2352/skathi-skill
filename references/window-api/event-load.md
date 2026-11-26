# DOMContentLoaded / load

> Fire once on `window` after the app's code has run, before the first frame.

Source: https://skathi.land/window-api/event-load/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/load_event

## Syntax

```ts
addEventListener("load", (event: Event) => void)
addEventListener("DOMContentLoaded", (event: Event) => void)
```

## Behavior

- Both fire once, after the app bundle has run. On Windows they fire before the window is first shown.

## Examples

### Measure startup time

```ts
addEventListener("load", () => {
  console.info("ready in " + Math.round(performance.now()) + " ms");
});
```

## Related

- [resize](event-resize.md)
