# isolation

> Creates a new stacking context, so blending inside it does not reach what is behind it.

Source: https://skathi.land/css/isolation/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/isolation

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `isolate` | Supported | 0.2.0 |  |

## Examples

### Keep a card's badge under an open menu

The badge's `z-index: 10` counts only inside the card, so the menu stays on top.

```css
.card {
  position: relative;
  isolation: isolate;
}
.card .badge {
  position: absolute;
  top: 8px;
  right: 8px;
  z-index: 10;
}
.menu {
  position: absolute;
  z-index: 5;
}
```

## Edge cases

- A value other than `auto`, `isolate` or a CSS-wide keyword prints an advisory.
- `opacity` below `1`, a `transform`, `clip-path`, `filter`, `backdrop-filter` and `mask` make a stacking context the same way.

## Related

- [mix-blend-mode](mix-blend-mode.md)
