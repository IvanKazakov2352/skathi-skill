# position-visibility

> Hides a positioned element whose anchor cannot be seen, or that does not fit.

Source: https://skathi.land/css/position-visibility/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position-visibility

## Behavior

- A hidden box takes no pointer events, and hides the boxes anchored to it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `anchors-visible` | Supported | 0.15.0 | The default: hidden while its default anchor is scrolled or clipped out of view. |
| `anchors-valid` | Supported | 0.15.0 | Hidden while it has no default anchor. |
| `no-overflow` | Supported | 0.15.0 | Hidden while it fits in none of its positions. |
| `always` | Supported | 0.15.0 |  |
| `anchors-valid no-overflow` | Supported | 0.15.0 |  |

## Examples

### Keep a popover open while its anchor is scrolled away

```css
.pinned-note {
  position: fixed;
  position-anchor: --row;
  position-area: right;
  position-visibility: always;
}
```

## Related

- [position-anchor](position-anchor.md)
- [position-try-fallbacks](position-try-fallbacks.md)
- [visibility](visibility.md)
