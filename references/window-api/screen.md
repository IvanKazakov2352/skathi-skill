# window.screen

> Describes the display the main window is on: its size and its work area, in CSS px.

Source: https://skathi.land/window-api/screen/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/screen

## Syntax

```ts
readonly window.screen: Screen // width, height, availWidth, availHeight, availLeft, availTop, colorDepth, pixelDepth, isExtended, orientation
```

## Behavior

- `availLeft`, `availTop`, `availWidth` and `availHeight` are the work area, without the taskbar or the Dock.
- `isExtended` is `true` when more than one display is connected.
- `colorDepth` and `pixelDepth` are `24`. The values are exact.
- It follows the main window to another display, and a change of the taskbar's size.

## Examples

### Open at a size that fits small screens

```ts
import { appWindow } from "skathi:app";

const width = Math.min(1280, screen.availWidth - 80);
const height = Math.min(800, screen.availHeight - 80);
appWindow.setContentBounds({ width, height });
```

## Edge cases

- `screen` never fires `change`.

## Instead

There is no list of displays. For a window on another monitor, use `<SkWindow cover="monitor" :monitor>` on Windows.

## Related

- [screen.orientation](screen-orientation.md)
- [appWindow.setBounds()](set-bounds.md)
- [<SkWindow monitor>](sk-window-monitor.md)
