# line-metrics

> Sets what a font contributes to the height of a line: CSS's metrics or whole pixels.

Source: https://skathi.land/css/line-metrics/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Inherited. Set it on the root to apply it across the app: `html { line-metrics: snapped }`.
- With `snapped`, `line-height: normal` is that box: Segoe UI at 13px is 18px tall with its baseline at 14, and the macOS system font at 13px is 16px with its baseline at 13. A `line-height` you declare keeps its meaning; the leading is then placed around the snapped box as `line-leading` says.
- The metrics are the font's OS/2 typographic ascent and descent when the font sets USE_TYPO_METRICS, and its `hhea` ascent and descent otherwise; the Windows ascent and descent are never used. For most fonts the three agree. Consolas is one where they do not: it is 14px tall at 13px under `snapped`, 15px under `auto`.
- In a line that mixes sizes, each run's box comes from its own font and size, and the line reaches as far above and below the shared baseline as its runs do.
- It applies to the text's layout, painting, selection and caret, `vertical-align`, `text-box-trim`, baseline alignment in flex and grid, `<input>`, `<textarea>` and `<sk-editor>`.
- The rules are the ones AppKit and SwiftUI use to size a label on macOS, and they are the same on every platform. Together with `line-leading: above` they put a label where a native macOS control does; see `line-leading`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 | As in CSS: `line-height: normal` is the font's ascent, descent and line gap, each rounded to a pixel, and the baseline is placed from the unrounded ascent and descent. |
| `snapped` | Supported | 0.2.0 | The font's box is its ascent and its descent, each rounded to a whole pixel, without the line gap. Where rounding would cut into the descender, the descent is rounded up instead. The baseline is the rounded ascent below the top of the box, so it falls on a whole pixel. |

## Limitations

- The descender is never clipped, for every font and size. AppKit grows the box this way only for its system font up to 21pt, so a 26px system-font label is 31px here and 30 in AppKit, and Inter at 13px is 17px here and 16 in AppKit.

## Related

- [line-leading](line-leading.md)
- [line-height](line-height.md)
- [text-box-trim](text-box-trim.md)
