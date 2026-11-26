# <input type=color>

> A form control that lets the user pick a color.

Source: https://skathi.land/web-platform/input-type-color/

- Kind: Element (DOM and events)
- Status in Skathi: Supported since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/input/color

## Behavior

- A click, Enter, Space or `showPicker()` opens a picker Skathi draws under the input: a saturation and brightness square, a hue wheel or a triangle, a hue slider, fields in hex, RGB, HSL, HSV or OKLCH, and the app's recent colors, in the input's light or dark `color-scheme`. On Windows it is a popup window of its own and may extend past the app's window; on macOS and Linux it is drawn inside the window.
- Dragging, the arrow keys and typing fire `input` as the color moves; Enter or a click outside commits with `change`; Escape restores the value the picker opened with.
- `value` follows the HTML standard: `#rrggbb` by default, `color(srgb r g b / a)` with `alpha`, and `color(display-p3 r g b)` with `colorspace="display-p3"`. Any CSS color can be assigned and is converted to the input's space.
- The input fires a cancelable `showpicker` event before any picker opens: `preventDefault()` keeps it closed so the app can show its own.
- `"colorPicker": "system"` in `sk.config.json` opens the OS color dialog instead. It ignores `alpha`, `colorspace` and `hdr`; its pick is converted to the input's space.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `alpha` | Supported | 0.5.0 | An alpha slider; `value` is `color(srgb r g b / a)` with 8-bit channels, or the `display-p3` form with `/ a`. |
| `colorspace="limited-srgb"` | Supported | 0.5.0 | The default: sRGB with 8-bit channels. |
| `colorspace="display-p3"` | Supported | 0.5.0 | The picker works in Display P3 coordinates and `value` is `color(display-p3 r g b)`, unrounded. Swatches are painted as the window shows them. |
| `hdr` | Supported | 0.5.0 | Skathi only. An intensity in stops, −10 to +10, multiplies the color; `value` is linear light that can pass 1: `color(srgb-linear r g b)`, or `color(display-p3-linear r g b)` with `display-p3`. |

## Limitations

- No eyedropper.

## Related

- [HTMLInputElement.showPicker()](html-input-element-show-picker.md)
- [showpicker](showpicker.md)
