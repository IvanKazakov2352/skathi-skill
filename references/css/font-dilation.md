# font-dilation

> Sets how much weight glyph edges get for the colour of the text.

Source: https://skathi.land/css/font-dilation/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: partial
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Inherited. Set it on the root to apply it across the app: `html { font-dilation: luminance }`.
- It applies under `"textRendering": "optimized"` in sk.config.json. Under `"skathi-mode"`, the default on Windows and Linux, it changes nothing: glyphs there are already thickened by their colour, as on macOS.
- It works with grayscale and ClearType text alike. Light-on-dark text at 14px gains about 6 to 15% ink, depending on the display scale and `font-smoothing`.
- It changes how the rasterized glyph is blended, not the glyph itself, so it costs no glyph cache space.
- It is not an accessibility contrast setting: it does not change colours, and `prefers-contrast` is unrelated.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 | The platform's correction, which leaves light text on a dark ground thinner than dark text on a light one. |
| `luminance` | Supported | 0.2.0 | More weight the lighter the text, in five steps of its luminance; dark text is unchanged. |

## Limitations

- On macOS it changes nothing: CoreGraphics already thickens each glyph by its colour, in the same five steps of luminance, and the result is blended as is.
- On Linux, under `"optimized"`, it is built into the renderer but has not been checked on a Linux display.

## Related

- [font-smoothing](font-smoothing.md)
- [text-rendering](text-rendering.md)
