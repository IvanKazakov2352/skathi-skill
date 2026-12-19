# appWindow.hdrOutput

> Reads or sets whether the main window asks for an HDR target.

Source: https://skathi.land/window-api/hdr-output/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.hdrOutput: boolean
```

## Behavior

- While it is `true` and the window's display is in HDR, the window draws into a half-float target, as it does while it shows a half-float `<sk-surface>`. Use it for HDR content the page does not paint itself, such as a native layer under the page, and for page colors above SDR white.
- While the window draws HDR, a color that computes to `color(srgb …)` or `color(srgb-linear …)` with channels above 1 shows above SDR white, as far as the element's [`dynamic-range-limit`](../css/dynamic-range-limit.md) and the display allow.
- It is a request. On an SDR display the window stays 8-bit, and it switches when the display's HDR mode is turned on. Setting `false` returns the window to 8-bit two seconds later, unless a surface still needs HDR.
- The initial value is `window.hdrOutput` from `sk.config.json`. It is reactive. It reads back what was asked for, not what the window draws; `outputHdr` in `surfacedisplaychange` and `SurfaceDisplay::output_hdr` report that.
- An HDR window takes about three times the memory of an 8-bit one for its target and its copy of the page.

## Examples

### Ask for HDR only while an HDR video plays

```ts
import { appWindow } from "skathi:app";

function onVideoChange(video: { hdr: boolean } | null): void {
  appWindow.hdrOutput = video?.hdr ?? false;
}
```

## Limitations

- On Linux the window stays 8-bit.

## Related

- [window.hdrOutput](config-window-hdr-output.md)
- [appWindow.setFinalColorParams()](set-final-color-params.md)
