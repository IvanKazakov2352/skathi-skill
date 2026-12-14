# list-style

> Sets a list item's marker type, position and image in one declaration.

Source: https://skathi.land/css/list-style/

- Kind: Shorthand (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/list-style

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `disc inside` | Supported | 0.2.0 |  |

## Examples

### Remove markers from a navigation list

```css
.nav-list {
  list-style: none;
  margin: 0px;
  padding: 0px;
}
```

### Number appendix sections in Roman numerals

```css
.appendix {
  list-style: upper-roman inside;
}
```

## Edge cases

- A shorthand whose type cannot be drawn still sets the position, and gives an advisory for the type.
- `list-style: none` removes markers that an ancestor's declaration would otherwise give.

## Related

- [list-style-type](list-style-type.md)
- [list-style-position](list-style-position.md)
- [list-style-image](list-style-image.md)
