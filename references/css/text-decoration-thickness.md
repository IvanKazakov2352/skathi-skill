# text-decoration-thickness

> Sets the thickness of text decoration lines.

Source: https://skathi.land/css/text-decoration-thickness/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration-thickness

## Behavior

- `auto` and `from-font` use the selected font's underline thickness. Percentages are relative to 1em.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |
| `from-font` | Supported | 0.2.0 |  |
| `10%` | Supported | 0.2.0 |  |

## Examples

### Draw a heavier underline under the active tab

```css
.tab.active {
  text-decoration-line: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 6px;
}
```

## Edge cases

- It applies to underlines only; a `line-through` keeps its default thickness.
- Only a length applies: `auto`, `from-font` and percentages are ignored without an advisory.

## Related

- [text-decoration](text-decoration.md)
- [text-underline-offset](text-underline-offset.md)
