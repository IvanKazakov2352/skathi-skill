# align-content

> Distributes the lines of a flex container or the tracks of a grid along the cross or block axis.

Source: https://skathi.land/css/align-content/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-content

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `baseline values` | Partial | 0.2.0 | Uses start alignment. |
| `center` | Supported | 0.2.0 |  |
| `baseline` | Supported | 0.2.0 |  |
| `space-between` | Supported | 0.2.0 |  |

## Examples

### Keep wrapped chip lines at the top of a tall box

Without it the lines stretch to share the box's height.

```css
.recipients {
  display: flex;
  flex-wrap: wrap;
  align-content: flex-start;
  height: 96px;
  gap: 4px;
}
```

## Related

- [align-items](align-items.md)
- [place-content](place-content.md)
