# mask-composite

> Combines each mask image with the layers below it.

Source: https://skathi.land/css/mask-composite/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-composite

## Behavior

- `subtract` keeps the part of the upper mask outside the lower masks. `exclude` keeps both non-overlapping parts.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `add` | Supported | 0.2.0 |  |
| `subtract` | Supported | 0.2.0 |  |
| `intersect` | Supported | 0.2.0 |  |
| `exclude` | Supported | 0.2.0 |  |

## Examples

### Outline a selected tile with a gradient ring

The tile needs `position: relative`; the ring has no children, so nothing inside it is covered.

```css
.tile.selected::after {
  content: "";
  position: absolute;
  inset: 0;
  padding: 2px;
  border-radius: inherit;
  background: conic-gradient(#22d3ee, #a78bfa, #22d3ee);
  mask:
    linear-gradient(#fff 0 0) content-box,
    linear-gradient(#fff 0 0);
  mask-composite: exclude;
}
```

## Edge cases

- `-webkit-mask-composite: xor` and `destination-out` read as `exclude`.
- In the ring, the element's own children paint whole, with an advisory; put the ring on an empty overlay.
- The ring is not applied over a `url()` background, with an advisory.

## Related

- [mask](mask.md)
