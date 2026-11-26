# ::selection

> Selects the part of the document the user has selected.

Source: https://skathi.land/css/pseudo-selection/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::selection

## Examples

### Color selected text in a transcript and in an input

```css
.transcript::selection {
  background-color: rgb(76 141 255 / 0.35);
  color: #ffffff;
}
.code-input::selection {
  background-color: rgb(255 196 0 / 0.4);
}
```

## Edge cases

- Selected text takes the `::selection` style of its nearest element that has one, so one rule on a container covers all the text inside it.
- In `<input>` and `<textarea>`, only `background-color` applies; `color` is ignored.
