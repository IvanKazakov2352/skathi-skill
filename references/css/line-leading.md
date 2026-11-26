# line-leading

> Sets where the difference between the line height and the font's box goes.

Source: https://skathi.land/css/line-leading/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Inherited. Works with either `line-metrics` value.
- 13px text with `line-height: 24px` and a 16px box: `split` puts the baseline at 17, `above` at 21.
- In a line that mixes sizes, each run places its own leading (its line height scaled by its size, as a unitless `line-height` does) and the line takes the most any run reaches above and below the shared baseline.
- macOS puts all the extra leading above the baseline when it scales a line, and controls centre the line box, not the capitals. `html { line-metrics: snapped; line-leading: above }` reproduces where AppKit and SwiftUI put a label: a 13px label is 16px tall with its baseline at 13, and a 24px button that centres it, with `display: flex; align-items: center` or equal padding, puts the baseline at 17.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `split` | Supported | 0.2.0 | As in CSS: half above the font's box and half below it. |
| `above` | Supported | 0.2.0 | All of it above the box, so the baseline sits the font's descent above the bottom of the line. A line height smaller than the box takes the difference from the top. |

## Related

- [line-metrics](line-metrics.md)
- [line-height](line-height.md)
- [vertical-align](vertical-align.md)
