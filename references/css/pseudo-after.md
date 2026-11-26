# ::after

> Creates a pseudo-element as the last child of an element, rendered from `content`.

Source: https://skathi.land/css/pseudo-after/

- Kind: Pseudo-element (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::after

## Behavior

- A string `content` is supported, including `content: ""` boxes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `:hover / :focus-visible before ::after` | Supported | 0.2.0 | Matches the originating element or an ancestor. |

## Examples

### Mark required fields

```css
.field-label.required::after {
  content: " *";
  color: #d93025;
}
```

### Flag links that open in the browser

```css
a.external::after {
  content: " ↗";
  font-size: 11px;
  color: #5f6368;
}
```

## Edge cases

- Without a `content` declaration, or with `content: none` or `normal`, no box is generated, whatever its size and background.
- `.menu:hover .item::after` and `.item:focus-visible::after` can create a box only while their state holds.
- `transition` and `animation` do not run on the generated box; animate a real child element instead.

## Related

- [::before](pseudo-before.md)
- [content](content.md)
