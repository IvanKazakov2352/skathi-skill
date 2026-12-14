# float

> Takes an element out of the flow and lets text and inline content wrap around it.

Source: https://skathi.land/css/float/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/float

## Behavior

- Use flex or grid.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `left` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: put an image beside a message with flex

```css
.message {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}
.message img {
  width: 48px;
  flex-shrink: 0;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use flex or grid.

## Related

- [clear](clear.md)
