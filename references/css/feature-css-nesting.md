# CSS nesting

> Nest selectors with & or an implicit descendant. Nested @media, @supports, @container and @layer blocks keep the parent selector. Declarations after a nested rule retain their source order.

Source: https://skathi.land/css/feature-css-nesting/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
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
