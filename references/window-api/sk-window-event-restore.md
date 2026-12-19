# <SkWindow @restore>

> Fires when the pop-out returns from minimization, including through native controls or OS shortcuts.

Source: https://skathi.land/window-api/sk-window-event-restore/

- Kind: Event (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @restore="saveState" />
```

## Behavior

- Use `onrestore` in Svelte. Both state values on the ref are current in the handler.
- Wayland can request minimization, but the compositor does not report it or allow programmatic restoration.

## Related

- [<SkWindow> restore()](sk-window-restore.md)
- [<SkWindow> minimized](sk-window-minimized.md)
