# flex-shrink

> Sets how much a flex item shrinks when the container is too small.

Source: https://skathi.land/css/flex-shrink/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-shrink

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `1` | Supported | 0.2.0 |  |

## Examples

### Keep an avatar round in a squeezed row

```css
.member {
  display: flex;
  align-items: center;
  gap: 8px;
}
.member-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  flex-shrink: 0;
}
```

## Edge cases

- An item does not shrink below its automatic minimum width, its min-content width, whatever its `flex-shrink`; set `min-width: 0` to let it go further.

## Related

- [flex](flex.md)
- [flex-grow](flex-grow.md)
- [flex-basis](flex-basis.md)
