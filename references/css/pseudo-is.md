# :is()

> Matches any supported argument and ignores invalid alternatives.

Source: https://skathi.land/css/pseudo-is/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:is

## Examples

### Space every heading level in the editor

```css
.editor :is(h1, h2, h3) {
  margin: 12px 0 4px;
  font-weight: 600;
}
```

### Share a section title style between two panels

```css
:is(.sidebar, .inspector) .section-title {
  font-size: 11px;
  text-transform: uppercase;
  color: #7d838c;
}
```

## Related

- [:where()](pseudo-where.md)
- [:not()](pseudo-not.md)
