# scale

> Scales both axes together or separately using numbers or percentages.

Source: https://skathi.land/css/scale/

- Kind: Property (Transforms)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scale

## Behavior

- Applied after translation and rotation and before the transform list. A Z factor other than one produces an advisory.
- X and Y axes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2` | Supported | 0.2.0 |  |
| `50% 2` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `1 2 3` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: Shrink a button while pressed

The `transition` stays on the base rule; one declared on a state rule is ignored.

```css
.primary-button {
  transition: transform 80ms ease;
}
.primary-button:active {
  transform: scale(0.97);
}
```

## Edge cases

- A declaration prints an advisory and changes nothing, and `getComputedStyle(el).scale` reads `none`.

## Related

- [transform](transform.md)
- [translate](translate.md)
- [rotate](rotate.md)
