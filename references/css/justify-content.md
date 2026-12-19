# justify-content

> Distributes flex items or grid tracks along the main or inline axis.

Source: https://skathi.land/css/justify-content/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/justify-content

## Behavior

- Physical left and right alignment are not supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `left` | Not planned | 0.2.0 |  |
| `right` | Not planned | 0.2.0 |  |
| `normal` | Supported | 0.2.0 |  |
| `center` | Supported | 0.2.0 |  |
| `space-between` | Supported | 0.2.0 |  |

## Examples

### Spread a title bar's title and window buttons apart

```css
.titlebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 32px;
}
```

### Center an empty state

```css
.empty {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100%;
}
```

## Related

- [justify-items](justify-items.md)
- [justify-self](justify-self.md)
- [place-content](place-content.md)
