# font-weight

> Sets how bold an element's text is.

Source: https://skathi.land/css/font-weight/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-weight

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `bold` | Supported | 0.2.0 |  |
| `450` | Supported | 0.2.0 |  |

## Examples

### Weight a dialog's title, body and emphasis

```css
.dialog-title {
  font-weight: 600;
}

.dialog-body {
  font-weight: 400;
}

.dialog-body strong {
  font-weight: bold;
}
```

## Edge cases

- `bolder` always gives `700`, whatever the parent's weight.
- A number is not rounded to a multiple of 100: `450` reaches the font as `450`.

## Limitations

- `lighter` gives 100.

## Related

- [font](font.md)
- [font-variation-settings](font-variation-settings.md)
