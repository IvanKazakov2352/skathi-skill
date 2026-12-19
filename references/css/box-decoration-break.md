# box-decoration-break

> Sets how the decoration of an inline text box continues across a line break.

Source: https://skathi.land/css/box-decoration-break/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/box-decoration-break

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `slice` | Supported | 0.2.0 | Paint one continuous decoration and cut it at each line break. |
| `clone` | Supported | 0.2.0 | Give each line its own padding, border, background and shadow. |

## Examples

### Round both ends of each line of a highlight

```css
.highlight {
  box-decoration-break: clone;
  background: #ffe580;
  padding-inline: 4px;
  border-radius: 3px;
}
```

## Edge cases

- Cloning works for plain text or a single text child. With mixed content, wrap each text run separately to repeat padding and rounded corners on every line.
