# font-style

> Selects a normal, italic or oblique face of the font.

Source: https://skathi.land/css/font-style/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-style

## Behavior

- On a variable font, `italic` sets the `ital` axis to 1, or the `slnt` axis to -14deg when the font has no `ital` axis, and `oblique <angle>` sets `slnt` to minus the angle; both stay within the axis and the face's `@font-face` `font-style` range.
- A face with neither axis and no italic face of its own is drawn upright on macOS and Linux; on Windows, DirectWrite slants it.
- On a variable font `italic` sets `ital` 1, or `slnt` -14deg without that axis, and `oblique` sets `slnt`; a face with neither is drawn upright on macOS and Linux and slanted by DirectWrite on Windows.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `italic` | Supported | 0.2.0 |  |
| `oblique 10deg` | Supported | 0.2.0 |  |

## Examples

### Italicize an empty-state message

```css
.empty-state {
  font-style: italic;
  color: #8a8f98;
}

.empty-state .file-name {
  font-style: normal;
}
```

## Related

- [font](font.md)
- [font-variation-settings](font-variation-settings.md)
