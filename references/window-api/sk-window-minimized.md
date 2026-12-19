# <SkWindow> minimized

> Reports whether the pop-out is minimized. The value updates before its event handler runs.

Source: https://skathi.land/window-api/sk-window-minimized/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly minimized: boolean
```

## Behavior

- Use `bind:minimized` in Svelte. On Wayland this stays false.
- Wayland can request minimization, but the compositor does not report it or allow programmatic restoration.

## Related

- [<SkWindow> minimize()](sk-window-minimize.md)
- [<SkWindow> restore()](sk-window-restore.md)
- [<SkWindow @minimize>](sk-window-event-minimize.md)
- [<SkWindow @restore>](sk-window-event-restore.md)
