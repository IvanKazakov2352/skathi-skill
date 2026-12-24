# position-try-order

> Sorts the positions a positioned element tries by the room they have.

Source: https://skathi.land/css/position-try-order/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position-try-order

## Behavior

- The element's own position is sorted with the others.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.15.0 |  |
| `most-width` | Supported | 0.15.0 |  |
| `most-height` | Supported | 0.15.0 |  |
| `most-block-size` | Supported | 0.15.0 |  |
| `most-inline-size` | Supported | 0.15.0 |  |

## Examples

### Open a long list on the side with more room

```css
.listbox {
  position: fixed;
  position-anchor: --field;
  position-area: bottom;
  position-try: most-height flip-block;
  max-height: 100%;
  overflow-y: auto;
}
```

## Related

- [position-try-fallbacks](position-try-fallbacks.md)
- [position-try](position-try.md)
