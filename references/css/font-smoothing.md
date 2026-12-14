# font-smoothing

> Sets whether text is antialiased in grayscale or with subpixel (ClearType) rendering.

Source: https://skathi.land/css/font-smoothing/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-smooth

## Behavior

- Inherited. Set the app-wide default on the root element: `html { font-smoothing: antialiased }`.
- Under `"textRendering": "skathi-mode"` in sk.config.json, the default on Windows and Linux, text is always grayscale and drawn as on macOS: `auto` and `subpixel-antialiased` thicken light text by its colour, and `antialiased` turns that off. The Windows and Linux rules below are those of `"optimized"`.
- `auto` keeps the platform rule. On Windows that is ClearType when the system has it on and the window has an opaque backdrop, and grayscale otherwise; the default Mica backdrop is not opaque, so a default window draws grayscale text.
- `antialiased` always draws grayscale.
- `subpixel-antialiased` draws ClearType on Windows whenever the system has it on, in a Mica or transparent window too. It is right only over opaque content: give the text, or a box behind it, an opaque background. Over a see-through part of the window the glyph edges keep their colour fringes against whatever shows through.
- `-webkit-font-smoothing` is read as `font-smoothing`; `sk check` suggests the unprefixed spelling.
- On Linux the values follow the Windows rules, with subpixel text when the GPU supports dual-source blending.
- On macOS text is always grayscale, as in native apps. `auto` and `subpixel-antialiased` draw it the way AppKit does: CoreGraphics thickens each glyph by an amount its colour selects, light text the most. `antialiased` turns that thickening off, as `-webkit-font-smoothing: antialiased` does in Safari, so text is thinner, light text on a dark ground most of all. With font smoothing turned off in System Settings no text is thickened.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `antialiased` | Supported | 0.2.0 |  |
| `subpixel-antialiased` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Grayscale text across the app

The property inherits, so the root sets the default and any subtree can override it.

```css
html {
  font-smoothing: antialiased;
}
```

### ClearType on an opaque panel in a Mica window

The panel's opaque background is what makes subpixel text right here.

```css
.editor {
  background: #1e1e1e;
  font-smoothing: subpixel-antialiased;
}
```

## Edge cases

- `font-smoothing: none` and other values log an advisory and are not applied.
- `-moz-osx-font-smoothing` is dropped without an advisory; `CSS.supports()` returns `false` for it.

## Limitations

- Text in a box drawn through its own layer, such as one with `clip-path`, a colour `filter` or a view transition snapshot, draws grayscale.

## Related

- [text-rendering](text-rendering.md)
- [font-dilation](font-dilation.md)
