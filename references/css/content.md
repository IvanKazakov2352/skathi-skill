# content

> Sets the content of `::before` and `::after` pseudo-elements.

Source: https://skathi.land/css/content/

- Kind: Property (Generated content and lists)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/content

## Behavior

- A literal string; counters and `attr()` generate nothing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `a string` | Supported | 0.2.0 |  |
| `attr()` | Not planned | 0.2.0 | Render the value as a real element. |
| `counter()` | Not planned | 0.2.0 | Render the value as a real element. |
| `url()` | Not planned | 0.2.0 | Render the value as a real element. |
| `open-quote` | Not planned | 0.2.0 | Render the value as a real element. |
| `none` | Supported | 0.2.0 |  |
| `"a"` | Supported | 0.2.0 |  |
| `counter(n)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `attr(data-x)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Separate breadcrumb items

The separator comes from CSS, so the template renders the items alone.

```css
.breadcrumbs {
  display: flex;
}
.crumb + .crumb::before {
  content: "/";
  margin: 0px 6px;
  color: #80868b;
}
```

## Edge cases

- Several strings concatenate: `content: "v" "2.1"` renders `v2.1`.
- `none` and `normal` generate no box.

## Limitations

- Only a string `content` is supported.

## Related

- [::before](pseudo-before.md)
- [::after](pseudo-after.md)
