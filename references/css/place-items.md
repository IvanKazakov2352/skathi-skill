# place-items

> Sets `align-items` and `justify-items` in one declaration.

Source: https://skathi.land/css/place-items/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/place-items

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `start end` | Supported | 0.2.0 |  |

## Examples

### Center a loading spinner in its pane

```css
.loading-pane {
  display: grid;
  place-items: center;
  height: 100%;
}
```

## Edge cases

- One value sets both axes; `normal` sets both to `stretch`.

## Related

- [align-items](align-items.md)
- [justify-items](justify-items.md)
