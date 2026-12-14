# font-variant-numeric

> Selects numeral glyphs such as tabular, old-style or slashed-zero figures.

Source: https://skathi.land/css/font-variant-numeric/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant-numeric

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `tabular-nums` | Supported | 0.2.0 |  |
| `normal` | Supported | 0.2.0 |  |

## Examples

### Keep a call timer's digits from jumping

```css
.call-timer {
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}

.invoice-total {
  font-variant-numeric: tabular-nums slashed-zero;
}
```

## Edge cases

- Each keyword turns on one OpenType feature: `tabular-nums` is `tnum`, `proportional-nums` `pnum`, `oldstyle-nums` `onum`, `lining-nums` `lnum`, `slashed-zero` `zero`, `diagonal-fractions` `frac`, `stacked-fractions` `afrc`, `ordinal` `ordn`.
- `normal` sets nothing, so it does not undo `tabular-nums` from an earlier rule; write `font-feature-settings: "tnum" 0` instead.
- An unknown keyword drops the declaration with an advisory.
- It shares one feature list with `font-feature-settings`, `font-variant-ligatures` and `font-kerning`: a later rule or a child that sets any of them replaces the whole list.

## Related

- [font-variant](font-variant.md)
- [font-feature-settings](font-feature-settings.md)
