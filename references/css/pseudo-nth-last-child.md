# :nth-last-child()

> Matches elements by their position among their siblings, counting from the end.

Source: https://skathi.land/css/pseudo-nth-last-child/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:nth-last-child

## Examples

### Show only the three newest toasts

New toasts are appended at the end, so everything before the last three is hidden.

```css
.toast:nth-last-child(n + 4) {
  display: none;
}
```
