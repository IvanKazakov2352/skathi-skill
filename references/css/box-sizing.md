# box-sizing

> Sets whether an element's declared width and height include its padding and border.

Source: https://skathi.land/css/box-sizing/

- Kind: Property (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/box-sizing

## Behavior

- With `content-box`, padding and borders add to the declared dimensions.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `border-box` | Supported | 0.2.0 |  |
| `content-box` | Supported | 0.2.0 |  |

## Examples

### Size a padded input to its declared width

The input is 240px wide including its padding and border, which is what every box does here.

```css
.search-input {
  box-sizing: border-box;
  width: 240px;
  padding: 6px 10px;
  border: 1px solid #444;
}
```

## Edge cases

- `content-box` prints an advisory in `sk dev`.
