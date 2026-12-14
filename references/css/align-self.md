# align-self

> Overrides `align-items` for one flex or grid item.

Source: https://skathi.land/css/align-self/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-self

## Behavior

- `auto` and `normal` cannot undo an earlier value.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `stretch` | Supported | 0.2.0 |  |
| `auto` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `normal` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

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

## Limitations

- `align-self: auto` and `align-self: normal` cannot undo an earlier value.

## Related

- [align-items](align-items.md)
- [place-self](place-self.md)
