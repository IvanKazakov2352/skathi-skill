# translate

> Moves an element, independently of `transform`.

Source: https://skathi.land/css/translate/

- Kind: Property (Transforms)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/translate

## Examples

### Instead: Slide a drawer in with transform

```css
.drawer {
  transform: translateX(-100%);
  transition: transform 200ms ease;
}
.drawer.open {
  transform: translateX(0);
}
```

## Edge cases

- A declaration prints an advisory and changes nothing, and `getComputedStyle(el).translate` reads `none`.

## Limitations

- Supports X and Y offsets. A nonzero Z offset is unsupported.

## Related

- [transform](transform.md)
- [rotate](rotate.md)
- [scale](scale.md)
- [@starting-style](at-starting-style.md)
