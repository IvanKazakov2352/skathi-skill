# font-family

> Sets a prioritized list of font families for an element's text.

Source: https://skathi.land/css/font-family/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-family

## Behavior

- Installed families, `@font-face` families, `serif`, `sans-serif`, `monospace` and `system-ui` are supported.
- Each character is drawn with the first family of the list that has a glyph for it, as in browsers, on every platform; an `@font-face` face only for the characters its `unicode-range` covers. One no family has goes to the platform's fallback, which differs by platform; one no font has is the first family's missing glyph. See [text rendering](../guides/text-rendering.md#characters-the-font-lacks).

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ui-monospace` | Partial | 0.2.0 | Not resolved on its own; list a fallback after it. |
| `ui-sans-serif` | Partial | 0.2.0 | Not resolved on its own; list a fallback after it. |
| `emoji` | Partial | 0.2.0 | Not resolved on its own; list a fallback after it. |
| `other newer generic families` | Partial | 0.2.0 | Not resolved on their own; list a fallback after them. |
| `serif` | Supported | 0.2.0 |  |
| `"Segoe UI", sans-serif` | Supported | 0.2.0 |  |

## Examples

### Ship a brand font with a system fallback

```css
@font-face {
  font-family: "Inter";
  src: url("./fonts/Inter.woff2") format("woff2");
}

:root {
  font-family: "Inter", system-ui, sans-serif;
}

.log-line {
  font-family: "Cascadia Code", ui-monospace, monospace;
}
```

### Draw toolbar icons from an icon font and labels from the text font

The icon family comes first: it draws the private-use icon glyphs and leaves the Latin label to the next family.

```css
@font-face {
  font-family: "App Icons";
  src: url("./fonts/app-icons.woff2") format("woff2");
}

.toolbar-button {
  font-family: "App Icons", "Inter", system-ui;
}
```

## Edge cases

- `sans-serif` resolves to the first installed of Arial, Helvetica and Liberation Sans; `serif` to Times New Roman, Times or Liberation Serif; `monospace` to Consolas, Menlo, DejaVu Sans Mono, Liberation Mono or Courier New; `system-ui` to the platform UI font.
- When the first family in the list is neither installed nor declared by `@font-face` or `FontFace`, a `missing-font` advisory names the family that draws the text instead.
- A `@font-face` family listed after an installed family is not used for the characters the installed one lacks: the system fallback font draws them, and an advisory says so. Put icon and subset families first.

## Related

- [@font-face](at-font-face.md)
- [font](font.md)
