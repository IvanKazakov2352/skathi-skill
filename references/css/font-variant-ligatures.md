# font-variant-ligatures

> Turns ligatures and contextual forms on or off.

Source: https://skathi.land/css/font-variant-ligatures/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant-ligatures

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `normal` | Supported | 0.2.0 |  |

## Examples

### Turn ligatures off in a code view

```css
.code-view {
  font-family: "Fira Code", monospace;
  font-variant-ligatures: none;
}

.code-view.ligatures {
  font-variant-ligatures: common-ligatures contextual;
}
```

## Edge cases

- `none` turns off `liga`, `clig`, `dlig`, `hlig` and `calt`; `no-common-ligatures` turns off only `liga` and `clig`, so a code font's contextual alternates stay.
- `normal` sets nothing and does not undo `none` from an earlier rule.

## Related

- [font-variant](font-variant.md)
- [font-feature-settings](font-feature-settings.md)
