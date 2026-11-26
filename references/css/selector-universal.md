# Universal selector (`*`)

> Matches elements of any type.

Source: https://skathi.land/css/selector-universal/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Universal_selectors

## Examples

### Use border-box sizing everywhere

```css
* {
  box-sizing: border-box;
}
```

### Keep every toolbar item at its own size

```css
.toolbar {
  display: flex;
  gap: 4px;
}
.toolbar > * {
  flex-shrink: 0;
}
```

## Edge cases

- The `hidden` attribute maps to `display: none` below every author rule, so `* { display: flex }` shows hidden elements again. Add `[hidden] { display: none }` after it.
