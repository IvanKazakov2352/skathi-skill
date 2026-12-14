# appWindow.setProgressBar()

> Shows progress on the app's taskbar button or Dock icon: a download, an export, a film's position.

Source: https://skathi.land/window-api/set-progress-bar/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setProgressBar(options: { status?: "none" | "normal" | "paused" | "error" | "indeterminate"; progress?: number }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.status` (optional) | `string` | `"normal"` (the default), `"paused"` and `"error"` show `progress`; `"indeterminate"` shows activity without an amount; `"none"` removes the bar. |
| `options.progress` (optional) | `number` | The fraction done, from 0 to 1. Values outside are clamped; a missing one is 0. |

Returns: `undefined`. An unknown status or an argument that is not an object throws a `TypeError`.

## Behavior

- Windows: the main window's taskbar button fills green, yellow when paused and red on error; indeterminate is the moving marquee.
- macOS: a bar is drawn across the bottom of the Dock icon, in the accent colour, yellow when paused and red on error; indeterminate is a full grey bar. The badge from `navigator.setAppBadge()` stays on top of it.
- Linux: the value is sent as the app's Unity launcher entry, which KDE Plasma's task manager, Dash to Dock and Plank draw on the icon. Paused, error and indeterminate look like normal there. The entry is matched by the desktop entry id: the `Builder::desktop_id` of an embedder, else the app's `"id"`.
- Like Electron's `win.setProgressBar()` with its `mode` option.

## Examples

### A player's position on the taskbar button

```ts
import { appWindow } from "skathi:app";

export function showPosition(video: HTMLVideoElement): void {
  const update = () =>
    appWindow.setProgressBar({
      status: video.paused ? "paused" : "normal",
      progress: video.duration ? video.currentTime / video.duration : 0,
    });
  for (const event of ["timeupdate", "play", "pause"]) video.addEventListener(event, update);
  video.addEventListener("emptied", () => appWindow.setProgressBar({ status: "none" }));
}
```

## Edge cases

- On Windows the bar belongs to the taskbar button: a window that has none yet (still hidden) or never will (`skipTaskbar`) shows nothing.

## Limitations

- Linux: a dock that does not read the Unity launcher entry (GNOME's own dash, for one) shows nothing.
- In a host built without the `badge` feature it throws a `NotSupportedError`.

## Related

- [appWindow.startDragging()](start-dragging.md)
