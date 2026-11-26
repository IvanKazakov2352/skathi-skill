# Vendor-prefixed properties

> Browser-specific spellings of properties, such as `-webkit-transform`, kept for older engines.

Source: https://skathi.land/css/feature-vendor-prefixes/

- Kind: Feature (Vendor prefixes)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- Skathi reads these `-webkit-` spellings as the unprefixed property, which then has that property's status: `-webkit-align-*`, `-webkit-animation*`, `-webkit-app-region`, `-webkit-appearance`, `-webkit-backdrop-filter`, `-webkit-backface-visibility`, `-webkit-background-clip`, `-webkit-background-origin`, `-webkit-background-size`, `-webkit-border-*-radius`, `-webkit-box-reflect`, `-webkit-box-shadow`, `-webkit-box-sizing`, `-webkit-clip-path`, `-webkit-column*`, `-webkit-filter`, `-webkit-flex*`, `-webkit-font-feature-settings`, `-webkit-font-smoothing`, `-webkit-hyphens`, `-webkit-justify-content`, `-webkit-line-clamp`, `-webkit-order`, `-webkit-perspective*`, `-webkit-text-fill-color`, `-webkit-text-size-adjust`, `-webkit-text-stroke*`, `-webkit-transform*`, `-webkit-transition*`, `-webkit-user-select`, `-webkit-writing-mode`.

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
- `-webkit-mask-*` is the exception: it is dropped with an advisory to use the unprefixed `mask-*`.
- The legacy flexbox does not lay out: `display: -webkit-box` lays out as `block`, `-webkit-box-orient`, `-webkit-box-align` and `-webkit-box-pack` are accepted and change nothing, and the other `-webkit-box-*` properties are not applied. Use `display: flex`.

## Instead

Write unprefixed properties.

## Related

- [-webkit-mask](webkit-mask.md)
- [font-smoothing](font-smoothing.md)
- [-webkit-text-fill-color](webkit-text-fill-color.md)
- [-webkit-text-stroke](webkit-text-stroke.md)
- [-webkit-box-reflect](webkit-box-reflect.md)
