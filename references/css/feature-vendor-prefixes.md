# Vendor-prefixed properties

> Browser-specific spellings of properties, such as `-webkit-transform`, kept for older engines.

Source: https://skathi.land/css/feature-vendor-prefixes/

- Kind: Feature (Vendor prefixes)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- Skathi recognizes the following vendor-prefixed declarations. Each has the support of the underlying property: `-webkit-align-content`, `-webkit-align-items`, `-webkit-align-self`, `-webkit-animation`, `-webkit-animation-delay`, `-webkit-animation-direction`, `-webkit-animation-duration`, `-webkit-animation-fill-mode`, `-webkit-animation-iteration-count`, `-webkit-animation-name`, `-webkit-animation-play-state`, `-webkit-animation-timing-function`, `-webkit-app-region`, `-webkit-appearance`, `-webkit-backdrop-filter`, `-webkit-backface-visibility`, `-webkit-background-clip`, `-webkit-background-origin`, `-webkit-background-size`, `-webkit-border-bottom-left-radius`, `-webkit-border-bottom-right-radius`, `-webkit-border-radius`, `-webkit-border-top-left-radius`, `-webkit-border-top-right-radius`, `-webkit-box-align`, `-webkit-box-decoration-break`, `-webkit-box-direction`, `-webkit-box-flex`, `-webkit-box-ordinal-group`, `-webkit-box-orient`, `-webkit-box-pack`, `-webkit-box-reflect`, `-webkit-box-shadow`, `-webkit-box-sizing`, `-webkit-clip-path`, `-webkit-column-count`, `-webkit-column-gap`, `-webkit-column-rule`, `-webkit-column-span`, `-webkit-column-width`, `-webkit-columns`, `-webkit-filter`, `-webkit-flex`, `-webkit-flex-basis`, `-webkit-flex-direction`, `-webkit-flex-flow`, `-webkit-flex-grow`, `-webkit-flex-shrink`, `-webkit-flex-wrap`, `-webkit-font-feature-settings`, `-webkit-font-smoothing`, `-webkit-hyphens`, `-webkit-justify-content`, `-webkit-line-clamp`, `-webkit-mask`, `-webkit-mask-clip`, `-webkit-mask-composite`, `-webkit-mask-image`, `-webkit-mask-mode`, `-webkit-mask-origin`, `-webkit-mask-position`, `-webkit-mask-repeat`, `-webkit-mask-size`, `-webkit-mask-source-type`, `-webkit-order`, `-webkit-perspective`, `-webkit-perspective-origin`, `-webkit-text-decoration-color`, `-webkit-text-fill-color`, `-webkit-text-size-adjust`, `-webkit-text-stroke`, `-webkit-text-stroke-color`, `-webkit-text-stroke-width`, `-webkit-transform`, `-webkit-transform-origin`, `-webkit-transform-style`, `-webkit-transition`, `-webkit-transition-delay`, `-webkit-transition-duration`, `-webkit-transition-property`, `-webkit-transition-timing-function`, `-webkit-user-select`, `-webkit-writing-mode`.

## Examples

### Keep a ported three-line clamp

The clamp comes from `-webkit-line-clamp` alone; `display: -webkit-box` lays out as `block`.

```css
.preview-text {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

### Draw a gradient border with the prefixed mask idiom

This two-layer ring is the one `-webkit-mask` pattern that applies, without an advisory.

```css
.gradient-border::after {
  content: "";
  position: absolute;
  inset: 0;
  padding: 1px;
  border-radius: inherit;
  background: linear-gradient(135deg, #7aa2ff, #c084fc);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
}
```

### Feature-test a prefixed property

Prints `true false`: a spelling Skathi reads answers as its property does, and a dropped one answers `false`.

```ts
const blurs = CSS.supports("-webkit-backdrop-filter", "blur(8px)");
const callout = CSS.supports("-webkit-touch-callout", "none");

console.log(blurs, callout);
```

## Edge cases

- `display: -webkit-flex` and `display: -ms-flexbox` lay out as `flex`.
- `-webkit-appearance: none` removes a control's native look like `appearance: none`; `-moz-appearance: none` is dropped.
- `-webkit-text-fill-color` takes a color or `currentColor`; any other value is dropped with an advisory.
- The legacy `-webkit-gradient()` function is not painted and prints an advisory; write `linear-gradient()`.

## Limitations

- Every other vendor-prefixed property (`-moz-`, `-ms-`, `-o-`, and the remaining `-webkit-` ones such as `-webkit-touch-callout` or `-webkit-tap-highlight-color`) is dropped without an advisory, as Chromium drops what it does not know.
- `-webkit-mask-*` applies when the same block has no unprefixed twin at the same importance.
- The legacy flexbox does not lay out: `display: -webkit-box` lays out as `block`, `-webkit-box-orient`, `-webkit-box-align` and `-webkit-box-pack` are accepted and change nothing, and the other `-webkit-box-*` properties are not applied. Use `display: flex`.

## Instead

Write unprefixed properties.

## Related

- [-webkit-mask](webkit-mask.md)
- [font-smoothing](font-smoothing.md)
- [-webkit-text-fill-color](webkit-text-fill-color.md)
- [-webkit-text-stroke](webkit-text-stroke.md)
- [-webkit-box-reflect](webkit-box-reflect.md)
