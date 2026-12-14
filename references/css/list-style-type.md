# list-style-type

> Sets the marker of a list item, such as a disc or a number.

Source: https://skathi.land/css/list-style-type/

- Kind: Property (Generated content and lists)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/list-style-type

## Behavior

- disc, circle, square, decimal, decimal-leading-zero, the alpha and roman styles.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `disc` | Supported | 0.2.0 |  |
| `circle` | Supported | 0.2.0 |  |
| `square` | Supported | 0.2.0 |  |
| `decimal` | Supported | 0.2.0 |  |
| `decimal-leading-zero` | Supported | 0.2.0 |  |
| `alphabetic (lower-alpha, upper-alpha, …)` | Supported | 0.2.0 |  |
| `roman (lower-roman, upper-roman)` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `a string` | Not planned | 0.2.0 | Use `::before { content: "…" }`. |
| `hebrew` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Number the steps of an onboarding list

The nested list declares its own type; without it, its items would take `decimal` from the outer list.

```css
ol.steps {
  list-style-type: decimal;
  padding-left: 24px;
}
ol.steps ol {
  list-style-type: lower-alpha;
}
```

## Edge cases

- Lists have no default marker: a `<ul>` or `<ol>` shows none until `list-style-type` or `list-style` is declared on the `<li>` or an ancestor.
- A number counts the `<li>`'s position among its parent's element children, from 1. `<ol start>`, `<ol reversed>` and `<li value>` are not read.
- Alphabetic markers continue past `z` as `aa`, `ab` and so on, and `decimal-leading-zero` pads to two digits (`07.`).
- An unsupported type, such as `hebrew` or a `@counter-style` name, is dropped with an advisory.

## Limitations

- Markers are drawn on `<li>` only.

## Related

- [list-style](list-style.md)
- [list-style-position](list-style-position.md)
- [list-style-image](list-style-image.md)
- [::marker](pseudo-marker.md)
