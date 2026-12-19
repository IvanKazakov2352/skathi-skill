# <SkWindow> maximized

> Opens a resizable pop-out maximized and exposes its current maximized state on the ref.

Source: https://skathi.land/window-api/sk-window-maximized/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :maximized="saved.maximized" />
```

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- Read the reactive `maximized` value from the Vue template ref or the Svelte `bind:this` ref. On macOS this reports AppKit zoom.

## Related

- [<SkWindow> maximize()](sk-window-maximize.md)
- [<SkWindow> toggleMaximize()](sk-window-toggle-maximize.md)
- [<SkWindow @maximize>](sk-window-event-maximize.md)
- [<SkWindow @unmaximize>](sk-window-event-unmaximize.md)
