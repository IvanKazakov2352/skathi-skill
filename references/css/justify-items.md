# justify-items

> Sets the default inline-axis alignment of the items of a grid container.

Source: https://skathi.land/css/justify-items/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/justify-items

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `center` | Supported | 0.2.0 |  |

## Examples

### Center icons in their grid cells

```css
.emoji-grid {
  display: grid;
  grid-template-columns: repeat(8, 36px);
  justify-items: center;
}
```

## Edge cases

- On a `display: block` container, a value other than `normal` or `stretch` shrinks each block child to its content width and places it, as `justify-self` does for one child.
- A child's `justify-self: auto` does not defer to it: it stretches the child.

## Related

- [justify-self](justify-self.md)
- [place-items](place-items.md)
