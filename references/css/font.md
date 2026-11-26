# font

> Sets the font's style, weight, size, line height and family in one declaration.

Source: https://skathi.land/css/font/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font

## Behavior

- A stylesheet inside an SVG can set `font` on SVG text.

## Examples

### Instead: set a label's font with the longhands

```css
.status-label {
  font-style: italic;
  font-weight: 600;
  font-size: 12px;
  line-height: 16px;
  font-family: "Inter", system-ui, sans-serif;
}
```

## Edge cases

- In an app stylesheet, `font: 600 12px/16px Inter` logs an advisory and the element keeps its inherited font. A stylesheet inside an SVG can set the shorthand on its text.
- `CSS.supports("font", "12px serif")` returns `false`.

## Instead

In app stylesheets, set the font longhands.

## Related

- [font-family](font-family.md)
- [font-size](font-size.md)
- [font-weight](font-weight.md)
- [font-style](font-style.md)
- [line-height](line-height.md)
