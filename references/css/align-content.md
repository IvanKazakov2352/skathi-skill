# align-content

> Distributes the lines of a flex container or the tracks of a grid along the cross or block axis.

Source: https://skathi.land/css/align-content/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-content

## Behavior

- `normal` and baseline alignment are not mapped.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Not planned | 0.2.0 | Prints an advisory and is not applied. |
| `baseline values` | Not planned | 0.2.0 | Print an advisory and are not applied. |
| `center` | Supported | 0.2.0 |  |
| `space-between` | Supported | 0.2.0 |  |
| `baseline` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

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
