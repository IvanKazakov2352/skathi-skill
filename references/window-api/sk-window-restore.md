# <SkWindow> restore()

> Restores a minimized pop-out or returns a maximized one to normal size.

Source: https://skathi.land/window-api/sk-window-restore/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
restore(): void
```

## Behavior

- Call this on a Vue template ref or a Svelte `bind:this` ref. Calls before `open` or after `close` do nothing.
- Wayland can request minimization, but the compositor does not report it or allow programmatic restoration.

## Related

- [<SkWindow @restore>](sk-window-event-restore.md)
- [<SkWindow> minimized](sk-window-minimized.md)
