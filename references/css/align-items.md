# align-items

> Sets the default alignment of the items of a flex or grid container on the cross or block axis.

Source: https://skathi.land/css/align-items/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-items

## Behavior

- `normal` is not mapped; `stretch` is the default.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Not planned | 0.2.0 | Prints an advisory; `stretch` is already the default. |
| `center` | Supported | 0.2.0 |  |
| `baseline` | Supported | 0.2.0 |  |

## Examples

### Center icons and labels in a toolbar

```css
.toolbar {
  display: flex;
  align-items: center;
  height: 40px;
  gap: 6px;
}
```

### Top-align an avatar with a multi-line message

```css
.message-row {
  display: flex;
  align-items: flex-start;
  gap: 8px;
}
.message-avatar {
  width: 36px;
  height: 36px;
  flex-shrink: 0;
}
```

## Related

- [align-self](align-self.md)
- [align-content](align-content.md)
- [place-items](place-items.md)
