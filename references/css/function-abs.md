# abs()

> Returns the absolute value of its argument.

Source: https://skathi.land/css/function-abs/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/abs

## Behavior

- Supported with constant arguments.

## Examples

### Size a selection from a drag in either direction

Set `--drag-x` and `--drag-y` from pointer events; dragging left or up gives a negative delta.

```css
.selection {
  width: abs(var(--drag-x));
  height: abs(var(--drag-y));
}
```

## Edge cases

- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
