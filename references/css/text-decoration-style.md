# text-decoration-style

> Sets the style of text decoration lines: solid, double, dotted, dashed or wavy.

Source: https://skathi.land/css/text-decoration-style/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration-style

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `solid` | Supported | 0.2.0 |  |
| `wavy` | Supported | 0.2.0 |  |
| `dotted` | Supported | 0.2.0 |  |
| `dashed` | Supported | 0.2.0 |  |
| `double` | Supported | 0.2.0 |  |

## Examples

### Mark a misspelled word with a wavy underline

```css
.misspelled {
  text-decoration-line: underline;
  text-decoration-style: wavy;
  text-decoration-color: #cf222e;
}
```

## Edge cases

- It styles underlines only; a `line-through` stays solid.
- `dotted`, `dashed` and `double` log an advisory.
- A style in another rule than the line still applies, in either order.

## Related

- [text-decoration](text-decoration.md)
