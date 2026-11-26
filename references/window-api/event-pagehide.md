# pagehide

> Fires on `window` once, as the app closes, before its windows disappear.

Source: https://skathi.land/window-api/event-pagehide/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/pagehide_event

## Syntax

```ts
addEventListener("pagehide", (event: Event) => void)
```

## Behavior

- It fires on every way the app closes or quits: `appWindow.close()`, `window.close()`, a user close that nobody cancelled, a tray `role: "quit"` item, the embedder closing the app, the session ending, and any other quit of the app.
- It fires once per run, also when several of these happen.
- Writes to `localStorage` made in the handler reach disk.

## Examples

### Save the open tabs on exit

```ts
export function persistTabs(tabs: () => string[]) {
  addEventListener("pagehide", () => {
    localStorage.setItem("open-tabs", JSON.stringify(tabs()));
  });
}
```

## Related

- [appWindow.close()](close.md)
- [close-requested](event-close-requested.md)
- [beforeunload](event-beforeunload.md)
- [unload](event-unload.md)
