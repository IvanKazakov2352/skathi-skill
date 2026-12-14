# appCapture.getSources()

> Lists the screens and the app windows that can be captured, each with a PNG thumbnail and, for windows, the app's icon.

Source: https://skathi.land/app-api/capture-get-sources/

- Kind: Method (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appCapture.getSources(
  types?: ("screen" | "window")[],
  options?: { thumbnailSize?: { width?: number; height?: number }; withIcons?: boolean },
): Promise<ScreenCaptureSource[]>

interface ScreenCaptureSource {
  id: string; // "screen:…" or "window:…"
  name: string;
  thumbnailDataUrl: string;
  appIconDataUrl: string | null;
  displayId: string;
  [key: string]: unknown;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `types` (optional) | `("screen" \| "window")[]` | Which kinds to list. Default: `["screen", "window"]`. |
| `options.thumbnailSize` (optional) | `{ width?: number; height?: number }` | The box the thumbnail fits in, keeping its aspect ratio; each side 0 to 1024. 0 skips thumbnails. Default: `320 × 180`. |
| `options.withIcons` (optional) | `boolean` | Include the window's app icon. Default: `true`. |

Returns: A promise for the sources: screens first, then windows.

## Behavior

- Every source has `kind` (`screen` or `window`), `bounds` (`x`, `y`, `width`, `height`), `width`, `height` and `thumbnailError` (why the thumbnail is empty, or `null`) beside the typed fields.
- A screen also has `deviceName`, `workArea` and `isPrimary`, and on macOS `scaleFactor`. Screens are named `Screen 1`, `Screen 2`, … and `appIconDataUrl` is `null`.
- A window has its title as `name` and `processId`, and on macOS `appName` and `bundleId`.
- On Windows, hidden and minimized windows, tool windows and owned windows such as dialogs are left out, and the list stops at 512 windows.
- On macOS, names and thumbnails count as screen recording: the first call shows the Screen Recording prompt and waits for the answer, on a thread of its own.
- The enumeration and the thumbnails run off the UI thread.

## Examples

### Pick the primary screen without asking

```ts
import { appCapture } from "skathi:app";

export async function primaryScreenId(): Promise<string | undefined> {
  const screens = await appCapture.getSources(["screen"], { thumbnailSize: { width: 0, height: 0 }, withIcons: false });
  return (screens.find((s) => s["isPrimary"] === true) ?? screens[0])?.id;
}
```

## Edge cases

- `getSources([])` resolves with an empty list without asking anything.
- A type other than `"screen"` or `"window"`, or a thumbnail side above 1024, rejects with a `TypeError`.
- When screen capture is denied, it rejects with an `Error` named `NotAllowedError`: "Permission denied by system", followed on macOS by where to turn it on. A dismissed macOS prompt rejects with "Permission dismissed".

## Limitations

- On Linux, it rejects with an `Error` named `NotSupportedError`.

## Related

- [appCapture.setPendingSource()](capture-set-pending-source.md)
- [appCapture.permission()](capture-permission.md)
- [appCapture](app-capture.md)
