# <SkWindow> unmaximize()

> Returns a maximized pop-out to its previous size.

Source: https://skathi.land/window-api/sk-window-unmaximize/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
unmaximize(): void
```

## Behavior

- Call this on a Vue template ref or a Svelte `bind:this` ref. Calls before `open` or after `close` do nothing.
- On Windows, a minimized pop-out returns to its normal size.

## Related

- [<SkWindow @unmaximize>](sk-window-event-unmaximize.md)
- [<SkWindow> maximized](sk-window-maximized.md)
