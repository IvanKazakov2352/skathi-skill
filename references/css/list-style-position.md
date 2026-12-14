# list-style-position

> Sets whether a list item's marker sits inside or outside its box.

Source: https://skathi.land/css/list-style-position/

- Kind: Property (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/list-style-position

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `inside` | Supported | 0.2.0 |  |
| `outside` | Supported | 0.2.0 |  |

## Examples

### Keep release-note bullets inside the column

With `inside`, the list needs no left padding for its markers.

```css
.release-notes {
  list-style-type: disc;
  list-style-position: inside;
  padding-left: 0px;
}
```

## Edge cases

- `outside`, the default, puts the marker in a 1.25rem box pulled into the space left of the `<li>`, so the list needs that much left padding or margin to show it.
- `inside` puts the same 1.25rem box at the start of the `<li>`, where it takes content width.
- It inherits from the nearest ancestor that declares it, as `list-style-type` does.

## Related

- [list-style](list-style.md)
- [list-style-type](list-style-type.md)
