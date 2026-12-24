# align-self

> Overrides `align-items` for one flex or grid item.

Source: https://skathi.land/css/align-self/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-self

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 | Uses the alignment set by the parent. |
| `normal` | Supported | 0.2.0 |  |
| `center` | Supported | 0.2.0 |  |
| `stretch` | Supported | 0.2.0 |  |
| `anchor-center` | Supported | 0.2.0 |  |

## Examples

### Align your own chat messages to the right

```css
.thread {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}
.bubble.mine {
  align-self: flex-end;
}
```

## Related

- [align-items](align-items.md)
- [place-self](place-self.md)
