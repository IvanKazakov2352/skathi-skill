# :last-of-type

> Matches an element that is the last of its type among its siblings.

Source: https://skathi.land/css/pseudo-last-of-type/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:last-of-type

## Examples

### Remove the gap after the last list item

```css
.thread li {
  margin-bottom: 8px;
}
.thread li:last-of-type {
  margin-bottom: 0;
}
```
