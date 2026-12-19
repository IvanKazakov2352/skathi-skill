# <SkWindow> minimize()

> Asks the OS to minimize the pop-out.

Source: https://skathi.land/window-api/sk-window-minimize/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
minimize(): void
```

## Behavior

- Call this on a Vue template ref or a Svelte `bind:this` ref. Calls before `open` or after `close` do nothing.
- Wayland can request minimization, but the compositor does not report it or allow programmatic restoration.
- On Windows an owned pop-out also minimizes with its owner.

## Related

- [<SkWindow @minimize>](sk-window-event-minimize.md)
- [<SkWindow> minimized](sk-window-minimized.md)
