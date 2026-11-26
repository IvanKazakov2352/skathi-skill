# window.innerWidth / innerHeight

> Reads the size of the area the app draws in, in CSS px.

Source: https://skathi.land/window-api/inner-width/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/innerWidth

## Syntax

```ts
readonly window.innerWidth: number
readonly window.innerHeight: number
```

## Behavior

- It is the box of the app's root, without the host's temporary title bar strip. Before the first frame it equals the client area.
- It always describes the main window, also from code in a pop-out. A pop-out's size comes from `<SkWindow @resize>`.
- It is not reactive. Listen to `resize` on `window`.

## Examples

### Keep a canvas the size of the window

```ts
export function fillWindow(canvas: HTMLCanvasElement) {
  const fit = () => {
    canvas.width = Math.round(innerWidth * devicePixelRatio);
    canvas.height = Math.round(innerHeight * devicePixelRatio);
  };
  fit();
  addEventListener("resize", fit);
}
```

## Related

- [window.outerWidth / outerHeight](outer-width.md)
- [resize](event-resize.md)
- [window.devicePixelRatio](device-pixel-ratio.md)
- [<SkWindow> width](sk-window-width.md)
