# Type selector

> Matches elements by tag name, such as `p` or `button`.

Source: https://skathi.land/css/selector-type/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Type_selectors

## Examples

### Set base styles for headings and buttons

```css
body {
  margin: 0;
  color: #e6e8eb;
  background-color: #16181c;
}
h2 {
  font-size: 15px;
  font-weight: 600;
}
button {
  padding: 4px 10px;
  border-radius: 6px;
}
```

## Edge cases

- `html`, `body` and `:root` all name the app's one root element, so `html body { }` matches nothing. Write a compound such as `body.dark` instead of `html.dark body`.
