# :nth-of-type()

> Matches elements by their position among siblings of the same type.

Source: https://skathi.land/css/pseudo-nth-of-type/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:nth-of-type

## Examples

### Stripe alternate paragraphs of a transcript

```css
.transcript p:nth-of-type(odd) {
  background-color: #1d2025;
}
```
