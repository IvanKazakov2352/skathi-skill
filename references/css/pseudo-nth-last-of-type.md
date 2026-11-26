# :nth-last-of-type()

> Matches elements by their position among siblings of the same type, counting from the end.

Source: https://skathi.land/css/pseudo-nth-last-of-type/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:nth-last-of-type

## Examples

### Remove the rule under the last changelog section

```css
.changelog section {
  border-bottom: 1px solid #2b2f36;
}
.changelog section:nth-last-of-type(1) {
  border-bottom: none;
}
```
