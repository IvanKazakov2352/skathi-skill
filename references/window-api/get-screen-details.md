# window.getScreenDetails()

> Lists every display with its position, size, work area, pixel ratio and name, and says which one holds the main window.

Source: https://skathi.land/window-api/get-screen-details/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/getScreenDetails

## Syntax

```ts
window.getScreenDetails(): Promise<ScreenDetails>

interface ScreenDetails extends EventTarget {
  readonly screens: readonly ScreenDetailed[];
  readonly currentScreen: ScreenDetailed;
  onscreenschange; oncurrentscreenchange;
}
interface ScreenDetailed extends Screen {
  readonly left, top, width, height: number;
  readonly availLeft, availTop, availWidth, availHeight: number;
  readonly devicePixelRatio: number;
  readonly label: string;
  readonly isPrimary: boolean;
  readonly isInternal: boolean;
  readonly hdrCapable: boolean | null;
  onchange;
}
```

Returns: A promise for the `ScreenDetails`, the same object on every call.

## Behavior

- Every rectangle is in the coordinates of `appWindow.getBounds()` and `setBounds()`, so a display's `left`/`top` and `availLeft`/`availTop` place a window on it directly. As in a browser, `0, 0` is the top-left corner of the primary display and y grows downward; a display left of or above it has negative `left` or `top`. On Windows the values are physical pixels divided by the main window's scale; on macOS they are points.
- `currentScreen` is the display the main window is on. `devicePixelRatio` is each display's own scale.
- `hdrCapable` is a Skathi extension. It says whether the display supports HDR, even if Windows HDR is off. On macOS it reflects the screen's potential EDR headroom. It is `null` on Linux and wherever the platform cannot tell.
- `screenschange` fires when a display is connected or removed, `currentscreenchange` when the main window moves to another display or that display changes, and a `ScreenDetailed`'s `change` when its own values change, including HDR support.
- `label` is the monitor's name (Windows: its EDID name, as in Display settings; macOS: `NSScreen.localizedName`). `isInternal` is `true` for a laptop's built-in panel.
- There is no permission prompt: a desktop app may read its displays.

## Examples

### Restore a window only where its display still is

```ts
import { appWindow } from "skathi:app";

export async function restore(saved: { x: number; y: number; width: number; height: number }): Promise<void> {
  const { screens } = await window.getScreenDetails();
  // The middle of the title bar: Windows counts invisible resize borders into the frame.
  const x = saved.x + saved.width / 2;
  const y = saved.y + 16;
  const onScreen = screens.some(
    (s) => x >= s.availLeft && x < s.availLeft + s.availWidth && y >= s.availTop && y < s.availTop + s.availHeight,
  );
  appWindow.setBounds(onScreen ? saved : { width: saved.width, height: saved.height });
}
```

## Edge cases

- The list is read the first time it is asked for; until then nothing watches the displays.
- A removed display's `ScreenDetailed` keeps its last values.

## Limitations

- Linux: `label` is empty, `isInternal` is `false`, and `devicePixelRatio` is the main window's for every display. Under Wayland the displays have the compositor's positions, but the window's own position is unknown, so the two cannot be compared.

## Related

- [window.screen](screen.md)
- [appWindow.getBounds()](get-bounds.md)
- [appWindow.setBounds()](set-bounds.md)
