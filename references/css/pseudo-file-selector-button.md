# ::file-selector-button

> Selects the button of an `<input type="file">`.

Source: https://skathi.land/css/pseudo-file-selector-button/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::file-selector-button

## Examples

### Match the file picker button to the app's buttons

```css
.upload::file-selector-button {
  margin-right: 8px;
  padding: 4px 12px;
  border: none;
  border-radius: 6px;
  background-color: #2b2f36;
  color: #e6e8eb;
}
```

## Edge cases

- Your declarations refine the built-in button, which has a gray background, a 1px border and a 3px radius; reset `border` if you do not want it.
- A state before it, as in `input:hover::file-selector-button`, drops the rule with an advisory.
