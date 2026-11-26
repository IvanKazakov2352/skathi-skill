# CSS nesting

> Writes a rule inside another rule (`.a { .b { } }`, `&`) so the inner selector is relative to the outer one.

Source: https://skathi.land/css/feature-css-nesting/

- Kind: Feature (Stylesheets)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Nesting_selector

## Examples

### Instead: write a toolbar's nested rules flat

```css
.toolbar {
  display: flex;
  gap: 4px;
}
.toolbar > .button {
  padding: 4px 8px;
}
.toolbar > .button:hover {
  background: #ffffff14;
}
```

## Limitations

- Nested rules are dropped without an advisory.

## Instead

Write the rules flat.
