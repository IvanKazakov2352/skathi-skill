# -webkit-mask

> The `-webkit-` spellings of the mask properties.

Source: https://skathi.land/css/webkit-mask/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- The unprefixed declaration wins when both occur in one block at the same importance.
- `-webkit-mask-composite` maps `source-over`, `source-out`, `source-in` and `xor` to `add`, `subtract`, `intersect` and `exclude`. Only a two-layer border ring accepts `destination-out`.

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

## Related

- [mask](mask.md)
- [mask-image](mask-image.md)
