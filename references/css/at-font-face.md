# @font-face

> Defines a custom font from a font file that `font-family` can then use.

Source: https://skathi.land/css/at-font-face/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@font-face

## Behavior

- TTF, OTF, WOFF and WOFF2 fonts are supported.
- `FontFace` from script works too.

## Examples

### Bundle a variable font for the whole app

```css
@font-face {
  font-family: "Inter";
  src: url("./fonts/InterVariable.woff2") format("woff2-variations");
  font-weight: 100 900;
}
body {
  font-family: "Inter", sans-serif;
}
```

### Lead the stack with an icon font limited to its code points

Latin text skips `App Icons` and is drawn with `Inter`; icon code points in the private use area are drawn with the icon font.

```css
@font-face {
  font-family: "App Icons";
  src: url("./fonts/app-icons.woff2") format("woff2");
  unicode-range: U+E000-E0FF;
}
.button-label {
  font-family: "App Icons", "Inter", sans-serif;
}
```

## Edge cases

- A face loads the first time text drawn in its family contains a character in its `unicode-range`; until then the text is drawn with the next font and then swaps. A family used only by empty elements never loads.
- `font-display: block` on a face whose file is in the app loads it with its stylesheet, whether or not text uses it, so no text is ever drawn in the fallback while it loads. From an http(s) URL it loads when text asks, as above. The other `font-display` values change nothing.
- `src: local()` is not consulted, with an advisory, and the next `url()` is loaded. A source whose `format()` is not `woff`, `woff2`, `truetype`, `opentype` or `collection` (with or without `-variations`) is skipped.
- A web family listed after an installed font in `font-family` loads only when the text has a character the installed font lacks. List the web family first to draw everything with it.
- An `@font-face` inside `@media` or `@supports` is declared whatever the condition.

## Related

- [font-family](font-family.md)
