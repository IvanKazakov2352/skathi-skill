# overflow

> Sets what happens to content that does not fit in an element's box: shown, clipped, or scrolled.

Source: https://skathi.land/css/overflow/

- Kind: Shorthand (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: discrete.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/overflow

## Behavior

- Values: `visible`, `hidden`, `clip`, `auto`, `scroll`.
- Animates discretely in `@keyframes` and `element.animate()`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 | Overlay scrollbars. |
| `scroll` | Supported | 0.2.0 | Overlay scrollbars. |
| `hidden` | Supported | 0.2.0 |  |

## Examples

### Clip a list to a rounded card

The rows are clipped at the card's curve, not at its square corners.

```css
.card {
  border-radius: 12px;
  overflow: hidden;
}
.card-row {
  height: 40px;
}
```

### Scroll a log panel

```css
.log-panel {
  height: 200px;
  overflow: auto;
  font-family: monospace;
}
```

## Edge cases

- With a `border` and `border-radius`, the content is clipped to the inner rounded edge, inside the border.
- `contain: paint` makes a `visible` axis compute to `clip`.
- An element that does not scroll reports `scrollTop` as `0` and ignores writes to it.

## Related

- [overflow-x](overflow-x.md)
- [overflow-y](overflow-y.md)
- [scrollbar-width](scrollbar-width.md)
- [scrollbar-color](scrollbar-color.md)
