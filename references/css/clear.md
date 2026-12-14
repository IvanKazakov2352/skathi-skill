# clear

> Moves an element below the floats that precede it.

Source: https://skathi.land/css/clear/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/clear

## Behavior

- Use flex or grid.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `both` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: start a footer on its own row with flex

```css
.article {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use flex or grid.

## Related

- [float](float.md)
