# <SkWindow @unmaximize>

> Fires when the pop-out leaves its maximized state, including through native controls or OS shortcuts.

Source: https://skathi.land/window-api/sk-window-event-unmaximize/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @unmaximize="saveState" />
```

## Behavior

- Use `onunmaximize` in Svelte. Both state values on the ref are current in the handler.

## Related

- [<SkWindow> unmaximize()](sk-window-unmaximize.md)
- [<SkWindow> maximized](sk-window-maximized.md)
