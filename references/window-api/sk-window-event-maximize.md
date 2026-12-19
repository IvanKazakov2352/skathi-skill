# <SkWindow @maximize>

> Fires when the pop-out becomes maximized, including through native controls or OS shortcuts.

Source: https://skathi.land/window-api/sk-window-event-maximize/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @maximize="saveState" />
```

## Behavior

- Use `onmaximize` in Svelte. Both state values on the ref are current in the handler.

## Related

- [<SkWindow> maximize()](sk-window-maximize.md)
- [<SkWindow> maximized](sk-window-maximized.md)
