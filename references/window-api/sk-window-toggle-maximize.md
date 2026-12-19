# <SkWindow> toggleMaximize()

> Switches a resizable pop-out between its normal and maximized sizes.

Source: https://skathi.land/window-api/sk-window-toggle-maximize/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
toggleMaximize(): void
```

## Behavior

- Call this on a Vue template ref or a Svelte `bind:this` ref. Calls before `open` or after `close` do nothing.
- Read the maximized value on the ref to choose a custom caption icon.

## Related

- [<SkWindow @maximize>](sk-window-event-maximize.md)
- [<SkWindow> maximized](sk-window-maximized.md)
