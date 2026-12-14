# writing-mode

> Sets whether lines of text are laid out horizontally or vertically.

Source: https://skathi.land/css/writing-mode/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/writing-mode

## Behavior

- SVG text supports vertical writing with `vertical-rl` and `vertical-lr`.
- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- Horizontal text only.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `vertical-rl` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Edge cases

- `CSS.supports("writing-mode", "vertical-rl")` returns `false` for app stylesheets. SVG text with `style="writing-mode: vertical-rl"` runs vertically.

## Limitations

- App layout uses horizontal writing.

## Related

- [text-orientation](text-orientation.md)
- [direction](direction.md)
