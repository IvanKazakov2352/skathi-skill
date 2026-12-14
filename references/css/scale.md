# scale

> Scales an element, independently of `transform`.

Source: https://skathi.land/css/scale/

- Kind: Property (Transforms)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scale

## Behavior

- Use `transform`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Instead

Use `transform`.

## Related

- [transform](transform.md)
- [translate](translate.md)
- [rotate](rotate.md)
