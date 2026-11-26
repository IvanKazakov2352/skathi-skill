# round()

> Rounds a value to a multiple of an interval, using a rounding strategy.

Source: https://skathi.land/css/function-round/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/round

## Behavior

- Supported with constant arguments.

## Examples

### Snap a panel width to an 8px grid

```css
.panel {
  --panel-width: 251px;
  width: round(var(--panel-width), 8px);
}
.panel.expanded {
  width: round(up, var(--panel-width), 8px);
}
```

## Edge cases

- The strategies are `nearest` (the default), `up`, `down` and `to-zero`.
- `nearest` rounds a half away from zero: `round(-10px, 4px)` gives `-12px`, where CSS specifies `-8px`.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
- Arguments in two units that only resolve per element, such as `1em` and `4px`, cannot be evaluated; in a size property the declaration is dropped with an advisory.
