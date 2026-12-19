# appWindow.setFinalColorParams()

> Copies 64 bytes into the parameter block that a window's finalColor shader reads.

Source: https://skathi.land/window-api/set-final-color-params/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setFinalColorParams(values: Float32Array, windowId?: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `values` | `Float32Array` | Exactly 16 floats in a view over a fixed, non-shared ArrayBuffer. The call copies the entire view. |
| `windowId` (optional) | `number` | The id of an open pop-out from SkWindow. Omit it to update the main window. |

## Behavior

- Call this on the main thread. Each window starts with 16 zeros. A call replaces all 16 values for that window and requests a frame. Later writes to the array take effect only when you call the method again.
- The Slang function reads four `float4` vectors in `ctx.params`. Array elements 0–3 fill `ctx.params[0].xyzw`, 4–7 fill `ctx.params[1]`, 8–11 fill `ctx.params[2]` and 12–15 fill `ctx.params[3]`. Your shader decides what each component means.
- Define `float4 finalColor(float4 color, RenderContext ctx)` in `shaders/render.slang`. See [Tinting a window](../guides/final-color.md) for the shader, the fields of `RenderContext` and the HDR behaviour.

## Examples

### Set the night light's strength, then clear it for a pop-out

The night light in the guide reads `ctx.params[0].x`. The main window keeps its tint when the inspector opens.

```ts
import { appWindow } from "skathi:app";

const params = new Float32Array(16);
params[0] = 0.75;
appWindow.setFinalColorParams(params);

function onInspectorOpen(id: number) {
  params[0] = 0;
  appWindow.setFinalColorParams(params, id);
}
```

## Edge cases

- A detached, resizable, shared or incorrectly sized view throws a `TypeError`, as does a value of another type.
- Pass a positive safe integer for `windowId`. The id is 0 before the pop-out opens and after it closes. Passing 0 throws a `TypeError`. An id that no longer names an open pop-out has no effect.

## Related

- [appWindow.hdrOutput](hdr-output.md)
- [<SkWindow> windowId](sk-window-window-id.md)
- [<SkWindow @open>](sk-window-event-open.md)
