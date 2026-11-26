# navigator.windowControlsOverlay.getTitlebarAreaRect()

> Returns the part of the title bar strip left to the app's content, in CSS px.

Source: https://skathi.land/window-api/get-titlebar-area-rect/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WindowControlsOverlay/getTitlebarAreaRect

## Syntax

```ts
navigator.windowControlsOverlay.getTitlebarAreaRect(): DOMRect
```

Returns: A plain object with `x`, `y`, `width`, `height`, `top`, `left`, `right`, `bottom` and `toJSON()`. All values are `0` while the overlay is not visible.

## Behavior

- `y` is `0`, and `x` is `0` on Windows and Linux. `width` is `innerWidth`, minus 138 px when the `titleBarOverlay` buttons are installed. `height` is the title bar height.
- On macOS, the area starts past the traffic lights. The default inset is 78 px and follows a custom horizontal position.
- It reads the state of the last frame.

## Examples

### Size a canvas-drawn title bar

```ts
export function drawTitlebar(canvas: HTMLCanvasElement, title: string) {
  const area = navigator.windowControlsOverlay.getTitlebarAreaRect();
  canvas.width = Math.round(area.width * devicePixelRatio);
  canvas.height = Math.round(area.height * devicePixelRatio);
  const ctx = canvas.getContext("2d")!;
  ctx.scale(devicePixelRatio, devicePixelRatio);
  ctx.fillText(title, 12, area.height / 2 + 4);
}
```

## Edge cases

- It is not a `DOMRect` instance: `instanceof DOMRect` is `false`.

## Related

- [env(titlebar-area-*)](env-titlebar-area.md)
- [navigator.windowControlsOverlay](window-controls-overlay.md)
- [geometrychange](event-geometrychange.md)
