# justify-self

> Overrides `justify-items` for one grid item.

Source: https://skathi.land/css/justify-self/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/justify-self

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `center` | Supported | 0.2.0 |  |

## Examples

### Pin one grid cell's content to the end

```css
.form-grid {
  display: grid;
  grid-template-columns: 120px 1fr;
  gap: 8px;
}
.form-grid .submit {
  grid-column: 2;
  justify-self: end;
}
```

## Edge cases

- On a child of a `display: block` container, `center`, `start` or `end` shrinks the child to its content width and places it in the line.

## Limitations

- `auto` and `normal` compute to `stretch` instead of taking the container's `justify-items`.

## Related

- [justify-items](justify-items.md)
- [place-self](place-self.md)
