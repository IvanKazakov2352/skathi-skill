# TrayOptions.icon

> The tray image: a packaged asset, a `data:` URL, or straight RGBA pixels drawn by the app.

Source: https://skathi.land/app-api/tray-icon/

- Kind: Interface (Tray)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
icon?: string | TrayPixels

interface TrayPixels {
  readonly width: number; // 1 to 512
  readonly height: number; // 1 to 512
  readonly data: Uint8Array | Uint8ClampedArray; // width * height * 4 bytes, straight RGBA
  readonly template?: boolean;
}
```

## Behavior

- A string that is not a `data:` URL names an asset inside the app's package, relative to its root (`assets/tray.png`); a query or fragment is ignored. It is read synchronously from the package, never from disk or the network.
- PNG, JPEG and SVG work. The source is fitted into a 128 px square, then into the size the platform draws: the small-icon size for the display scale on Windows, an 18 pt square at 1x and 2x on macOS.
- An SVG (a path ending in `.svg`, or a `data:image/svg+xml` URL) is a template icon. `template: true` does the same for pixels: only the alpha channel is used, drawn in the taskbar's foreground colour on Windows and as a template image in the macOS menu bar, so it follows light and dark.
- On macOS, a one-tone grey icon is drawn as a template even without `template`, since it would otherwise vanish on one of the two menu bar appearances.
- Pixels are copied during `set()`; the array can be reused afterwards.
- On Windows, the icon is redrawn when the theme or the display scale changes.

## Examples

### Draw a status dot in code

```ts
import type { TrayPixels } from "@skathi-native/runtime";
import { appTray } from "skathi:app";

function dot(rgb: [number, number, number], size = 32): TrayPixels {
  const data = new Uint8ClampedArray(size * size * 4);
  const r = size / 2;
  for (let y = 0; y < size; y++)
    for (let x = 0; x < size; x++) {
      const inside = (x + 0.5 - r) ** 2 + (y + 0.5 - r) ** 2 <= (r - 2) ** 2;
      data.set([...rgb, inside ? 255 : 0], (y * size + x) * 4);
    }
  return { width: size, height: size, data };
}

export function setOnline(online: boolean): void {
  appTray.set({ icon: dot(online ? [46, 160, 67] : [140, 140, 140]), tooltip: online ? "Online" : "Offline" });
}
```

### A monochrome glyph that follows the theme

A `data:` URL also works under `sk dev`, where there is no package to read an asset path from.

```ts
import { appTray } from "skathi:app";

const glyph =
  "data:image/svg+xml," +
  encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16"><circle cx="8" cy="8" r="6"/></svg>');

appTray.set({ icon: glyph, tooltip: "Recorder" });
```

## Edge cases

- Under `sk dev` the app is not packaged, so an asset path throws a `TypeError` saying the asset is not packaged. Use a `data:` URL or pixels there, or build the app.
- A string longer than 3 MiB, an image over 2 MiB, or a raster wider or taller than 4096 px throws a `TypeError`.
- `data` must be exactly `width * height * 4` bytes and not a view of a `SharedArrayBuffer`; a `Uint8Array` view at an offset into a larger buffer is fine.

## Limitations

- On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`.

## Related

- [appTray.set()](tray-set.md)
- [appTray](app-tray.md)
