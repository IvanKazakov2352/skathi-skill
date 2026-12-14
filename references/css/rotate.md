# rotate

> Rotates an element, independently of `transform`.

Source: https://skathi.land/css/rotate/

- Kind: Property (Transforms)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/rotate

## Behavior

- Z-axis rotations.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.7.0 |  |
| `45deg` | Supported | 0.7.0 |  |
| `calc(360deg / sibling-count() * sibling-index())` | Supported | 0.7.0 |  |
| `x 45deg` | Unsupported | 0.7.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: Turn an icon with transform

```css
.refresh-icon.busy {
  transform: rotate(180deg);
  transition: transform 300ms ease;
}
```

## Edge cases

- A declaration prints an advisory and changes nothing, and `getComputedStyle(el).rotate` reads `none`.

## Limitations

- Supports rotation around the Z axis.

## Related

- [transform](transform.md)
- [translate](translate.md)
- [scale](scale.md)
- [sibling-index()](function-sibling-index.md)
