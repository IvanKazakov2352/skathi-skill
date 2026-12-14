# flex-direction

> Sets the direction flex items are placed in: row or column, normal or reversed.

Source: https://skathi.land/css/flex-direction/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-direction

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `row` | Supported | 0.2.0 |  |
| `column` | Supported | 0.2.0 |  |

## Examples

### Stack a settings form vertically

```css
.settings-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
```

### Right-align dialog buttons with the first one rightmost

```css
.dialog-actions {
  display: flex;
  flex-direction: row-reverse;
  gap: 8px;
}
```

## Related

- [flex-wrap](flex-wrap.md)
- [flex-flow](flex-flow.md)
