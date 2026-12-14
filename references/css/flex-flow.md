# flex-flow

> Sets `flex-direction` and `flex-wrap` in one declaration.

Source: https://skathi.land/css/flex-flow/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-flow

## Behavior

- A half left out resets to its initial value: `flex-flow: wrap` is `row wrap`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `row wrap` | Supported | 0.4.0 |  |
| `column` | Supported | 0.4.0 |  |
| `wrap-reverse` | Supported | 0.4.0 |  |

## Examples

### A wrapping row of tags

```css
.tags {
  display: flex;
  flex-flow: row wrap;
  gap: 6px;
}
```

## Edge cases

- The two values can come in either order: `wrap column` is `column wrap`.

## Related

- [flex-direction](flex-direction.md)
- [flex-wrap](flex-wrap.md)
