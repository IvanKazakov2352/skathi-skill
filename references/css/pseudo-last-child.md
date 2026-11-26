# :last-child

> Matches an element that is the last of its siblings.

Source: https://skathi.land/css/pseudo-last-child/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:last-child

## Examples

### Separate breadcrumb items except after the last

```css
.crumb:not(:last-child)::after {
  content: "/";
  margin: 0 6px;
  color: #7d838c;
}
```
