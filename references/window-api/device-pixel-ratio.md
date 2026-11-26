# window.devicePixelRatio

> Reads how many device pixels make one CSS pixel on the main window's display.

Source: https://skathi.land/window-api/device-pixel-ratio/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/devicePixelRatio

## Syntax

```ts
readonly window.devicePixelRatio: number
```

## Behavior

- It equals `appWindow.scaleFactor`. A change fires `resize` on `window`.

## Examples

### Draw sharp lines on a canvas

```ts
export function setupCanvas(canvas: HTMLCanvasElement, width: number, height: number) {
  canvas.width = Math.round(width * devicePixelRatio);
  canvas.height = Math.round(height * devicePixelRatio);
  canvas.style.width = width + "px";
  canvas.style.height = height + "px";
  canvas.getContext("2d")!.scale(devicePixelRatio, devicePixelRatio);
}
```

## Related

- [appWindow.scaleFactor](scale-factor.md)
- [window.innerWidth / innerHeight](inner-width.md)
