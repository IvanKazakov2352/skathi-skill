# app-region

> Marks the elements by which the user drags the window, as in an installed web app.

Source: https://skathi.land/window-api/app-region/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0

## Syntax

```ts
app-region: drag | no-drag;
-webkit-app-region: drag | no-drag;
window-drag: move | none;
```

## Behavior

- It inherits: every descendant drags until one sets `no-drag`.
- On Windows, the OS moves the window, with double-click to maximize and Aero Snap.
- On macOS, the host moves the window, and a double-click does what the user chose in System Settings for a title bar double-click.
- On Linux, the host moves the window, and a double-click toggles maximize.
- Clicks inside a drag region still reach the element, unlike in a browser; `sk dev` advises `no-drag` on elements with click listeners there.
- It works in a pop-out with `chrome="hidden"`.
- The first drag region the app paints removes the host's temporary title bar strip.
- See [app-region](../css/app-region.md) in the CSS reference.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `drag` | Supported | 0.2.0 | The element and its descendants drag the window. `move` is the `window-drag` spelling. |
| `no-drag` | Supported | 0.2.0 | Takes the element out of an ancestor's drag region. `none` is the `window-drag` spelling. |

## Examples

### A draggable title bar with a search field

```vue
<template>
  <header class="titlebar">
    <span class="app-name">Atlas</span>
    <input class="search" placeholder="Search" />
  </header>
</template>

<style scoped>
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  app-region: drag;
}
.search {
  app-region: no-drag;
}
</style>
```

## Edge cases

- Under `titleBarStyle: "default"`, it does nothing, with an advisory.

## Related

- [--window-control](window-control.md)
- [appWindow.startDragging()](start-dragging.md)
- [window.titleBarFallback](config-window-title-bar-fallback.md)
- [env(titlebar-area-*)](env-titlebar-area.md)
