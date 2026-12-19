# :placeholder-shown

> Matches an input or textarea that is showing its placeholder.

Source: https://skathi.land/css/pseudo-placeholder-shown/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:placeholder-shown

## Examples

### Hide the clear button while the placeholder is visible

```css
input:placeholder-shown + .clear {
  display: none;
}
```

## Edge cases

- An empty value alone is insufficient. Supply a placeholder on the input or textarea.
