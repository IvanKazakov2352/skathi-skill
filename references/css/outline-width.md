# outline-width

> Sets the width of an element's outline.

Source: https://skathi.land/css/outline-width/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/outline-width

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |

## Examples

### Thicken the ring of a selected tile

```css
.tile {
  outline: 1px solid #3f3f46;
}
.tile.selected {
  outline-width: 3px;
  outline-color: #3b82f6;
}
```

## Edge cases

- `thin`, `medium` and `thick` are `1px`, `3px` and `5px`.

## Limitations

- `dotted` draws dashed.

## Related

- [outline](outline.md)
- [outline-color](outline-color.md)
- [outline-style](outline-style.md)
- [outline-offset](outline-offset.md)
