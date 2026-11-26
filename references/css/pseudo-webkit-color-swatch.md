# ::-webkit-color-swatch

> Selects the color swatch of a color input in WebKit and Blink browsers.

Source: https://skathi.land/css/pseudo-webkit-color-swatch/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- Styles range and color inputs.

## Examples

### Round a color picker's swatch

```css
.swatch {
  width: 28px;
  height: 28px;
}
.swatch::-webkit-color-swatch-wrapper {
  padding: 0;
}
.swatch::-webkit-color-swatch {
  border: none;
  border-radius: 6px;
}
```

## Edge cases

- The swatch sits in a wrapper with 2px of padding, which `::-webkit-color-swatch-wrapper` styles.
- The swatch is filled with the input's `value`. A value that is not a 3, 4, 6 or 8 digit hex color paints black, and alpha digits are ignored.
