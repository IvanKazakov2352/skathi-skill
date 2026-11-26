# -webkit-mask

> The `-webkit-` spellings of the mask properties.

Source: https://skathi.land/css/webkit-mask/

- Kind: Property (Effects)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned

## Examples

### Instead: Write the unprefixed mask

```css
.icon-bell {
  width: 18px;
  height: 18px;
  background: currentColor;
  mask: url("icons/bell.svg") center / contain no-repeat;
}
```

## Edge cases

- In the gradient-border ring idiom (two opaque gradient layers, the top one at `content-box`), `-webkit-mask` is accepted without an advisory, so the usual prefixed and unprefixed pair stays quiet.

## Limitations

- Dropped with an advisory.

## Instead

Use the unprefixed property.

## Related

- [mask](mask.md)
- [mask-image](mask-image.md)
