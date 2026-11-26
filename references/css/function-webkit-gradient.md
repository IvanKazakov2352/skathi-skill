# -webkit-gradient()

> WebKit's legacy syntax for linear and radial gradients.

Source: https://skathi.land/css/function-webkit-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned

## Examples

### Instead: Rewrite a legacy gradient in standard syntax

This replaces `-webkit-gradient(linear, left top, left bottom, from(#fff), to(#e5e5e5))`.

```css
.toolbar {
  background-image: linear-gradient(to bottom, #ffffff, #e5e5e5);
}
```

## Edge cases

- A `-webkit-gradient()` layer is not painted, with an advisory.

## Instead

Write a standard gradient.

## Related

- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
