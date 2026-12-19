# border-style

> Sets the line style of an element's border.

Source: https://skathi.land/css/border-style/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-style

## Behavior

- Each side has its own style. A double border thinner than three CSS pixels draws solid.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `solid` | Supported | 0.2.0 |  |
| `dashed` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `hidden` | Supported | 0.2.0 |  |
| `dotted` | Supported | 0.2.0 |  |
| `double` | Supported | 0.2.0 |  |
| `groove` | Partial | 0.2.0 | Drawn solid. |
| `ridge` | Partial | 0.2.0 | Drawn solid. |
| `inset` | Partial | 0.2.0 | Drawn solid. |
| `outset` | Partial | 0.2.0 | Drawn solid. |

## Examples

### Outline a placeholder slot with a dashed border

```css
.widget-slot {
  min-height: 80px;
  border-width: 1px;
  border-style: dashed;
  border-color: #52525b;
  border-radius: 8px;
}
```

## Edge cases

- `none` and `hidden` set that side's width to `0` and leave the other sides as they are.
- A drawn-solid value (`dotted`, `double`, `groove` and the rest) prints an advisory.

## Related

- [border](border.md)
