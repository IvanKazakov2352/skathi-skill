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

- `clone` takes room for the padding and border at both ends of every line, so the text may wrap earlier.
- Neither value repeats a `url()` background image for each line: the image covers the whole element.
