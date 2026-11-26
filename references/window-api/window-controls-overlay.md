# navigator.windowControlsOverlay

> The web's Window Controls Overlay API for the main window: where the app's title bar area is, and when it changes.

Source: https://skathi.land/window-api/window-controls-overlay/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/windowControlsOverlay

## Syntax

```ts
readonly navigator.windowControlsOverlay: WindowControlsOverlay // visible, getTitlebarAreaRect(), ongeometrychange
```

## Behavior

- It describes the main window. A pop-out has no overlay object; use `env(titlebar-area-*)` in its CSS.
- Code written for an installed web app with `display_override: ["window-controls-overlay"]` runs unchanged.
- On macOS, the area starts past the traffic lights. The default inset is 78 px and follows a custom horizontal position.

## Examples

### Lay out a search field in the free part of the title bar

```ts
const overlay = navigator.windowControlsOverlay;

export function fitSearch(search: HTMLElement) {
  const fit = () => {
    const area = overlay.getTitlebarAreaRect();
    search.style.maxWidth = Math.max(0, area.width - 240) + "px";
  };
  overlay.addEventListener("geometrychange", fit);
  fit();
}
```

## Related

- [navigator.windowControlsOverlay.visible](visible.md)
- [navigator.windowControlsOverlay.getTitlebarAreaRect()](get-titlebar-area-rect.md)
- [geometrychange](event-geometrychange.md)
- [env(titlebar-area-*)](env-titlebar-area.md)
