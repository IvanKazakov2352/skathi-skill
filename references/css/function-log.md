# log()

> Returns the logarithm of a number, in base e or a given base.

Source: https://skathi.land/css/function-log/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/log

## Behavior

- Supported with constant arguments.

## Examples

### Draw file sizes on a logarithmic scale

A 1 KB file draws 72px wide and a 1 MB file 144px.

```css
.size-bar {
  width: calc(log(var(--bytes), 10) * 24px);
  height: 6px;
}
```

## Edge cases

- `log()` takes plain numbers only; the second argument is the base, and without it the base is e.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
