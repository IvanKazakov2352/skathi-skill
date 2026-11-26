# :enabled

> Matches form controls that are enabled.

Source: https://skathi.land/css/pseudo-enabled/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:enabled

## Examples

### Show hover feedback only on buttons that can be used

```css
button:enabled:hover {
  background-color: #2b2f36;
}
```

## Edge cases

- It matches every element without a `disabled` attribute, not only form controls, so qualify it with a type or class as in the example.
