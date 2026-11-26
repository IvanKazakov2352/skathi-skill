# getComputedStyle

> Returns the resolved values of the CSS properties of an element.

Source: https://skathi.land/web-platform/get-computed-style/

- Kind: Method (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/getComputedStyle

## Behavior

- The DOM is Skathi's element tree, rendered natively.

## Examples

### Draw a canvas chart in the theme's colors

Custom properties resolve through the cascade, so a theme class on an ancestor changes the result.

```ts
export function themeColors(chart: HTMLCanvasElement) {
  const style = getComputedStyle(chart);
  return {
    line: style.getPropertyValue("--chart-line").trim(),
    grid: style.getPropertyValue("--chart-grid").trim(),
    text: style.color,
  };
}
```

### Wait for a closing transition before unmounting

```ts
export function closeDuration(drawer: HTMLElement): number {
  const value = getComputedStyle(drawer).transitionDuration.split(",")[0]!.trim();
  return value.endsWith("ms") ? parseFloat(value) : parseFloat(value) * 1000;
}
```

## Edge cases

- `transform` reads the function list from the cascade, such as `rotate(45deg)`, not the `matrix()` a browser returns.
- `width` and `height` are the laid-out size in `px`, also when the CSS value is `auto`.
- The object is live: each read returns the current value. Writing to it throws a `NoModificationAllowedError`.
- An argument that is not an element reads the root element's style instead of throwing.

## Limitations

- Only a set of properties is published: `display`, `position`, `visibility`, `overflow`, `overflow-x`, `overflow-y`, `opacity`, `z-index`, `pointer-events`, `transform`, `backdrop-filter`, `animation-name`, `animation-duration`, `animation-delay`, `animation-fill-mode`, `transition-property`, `transition-duration`, `transition-delay`, `width`, `height`, `padding-*`, `margin-*`, `border-*-width`, `direction`, `font-size`, `color`, `text-shadow` and every custom property. Any other property reads `""`, with an advisory.
- `translate`, `rotate`, `scale`, `perspective`, `filter` and `contain` always read `none`, `will-change` and `scrollbar-gutter` read `auto`, `container-type` reads `normal` and `direction` reads `ltr`.

## Related

- [Elements and attributes](elements-and-attributes.md)
- [elementFromPoint](element-from-point.md)
- [scrollIntoView](scroll-into-view.md)
