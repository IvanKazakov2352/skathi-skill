# getComputedStyle

> Returns the resolved values of the CSS properties of an element.

Source: https://skathi.land/web-platform/get-computed-style/

- Kind: Method (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/getComputedStyle

## Syntax

```ts
getComputedStyle(elt: Element): CSSStyleDeclaration
```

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

## Types

### CSSStyleDeclaration

Any property assignment reaches the host's style; the common ones are typed.

```ts
interface CSSStyleDeclaration {
    cssText: string;
    readonly length: number;
    item(index: number): string;
    getPropertyValue(property: string): string;
    getPropertyPriority(property: string): string;
    setProperty(property: string, value: string | null, priority?: string): void;
    removeProperty(property: string): string;
    alignContent: string;
    alignItems: string;
    alignSelf: string;
    animation: string;
    aspectRatio: string;
    background: string;
    backgroundColor: string;
    backgroundImage: string;
    border: string;
    borderColor: string;
    borderRadius: string;
    borderWidth: string;
    bottom: string;
    boxShadow: string;
    boxSizing: string;
    clipPath: string;
    color: string;
    columnGap: string;
    cursor: string;
    display: string;
    filter: string;
    flex: string;
    flexBasis: string;
    flexDirection: string;
    flexGrow: string;
    flexShrink: string;
    flexWrap: string;
    fontFamily: string;
    fontSize: string;
    fontStyle: string;
    fontWeight: string;
    gap: string;
    gridTemplateColumns: string;
    gridTemplateRows: string;
    height: string;
    inset: string;
    justifyContent: string;
    left: string;
    letterSpacing: string;
    lineHeight: string;
    margin: string;
    marginBottom: string;
    marginLeft: string;
    marginRight: string;
    marginTop: string;
    maxHeight: string;
    maxWidth: string;
    minHeight: string;
    minWidth: string;
    objectFit: string;
    opacity: string;
    outline: string;
    overflow: string;
    overflowX: string;
    overflowY: string;
    padding: string;
    paddingBottom: string;
    paddingLeft: string;
    paddingRight: string;
    paddingTop: string;
    pointerEvents: string;
    position: string;
    right: string;
    rowGap: string;
    textAlign: string;
    textDecoration: string;
    textOverflow: string;
    top: string;
    transform: string;
    transformOrigin: string;
    transition: string;
    userSelect: string;
    visibility: string;
    whiteSpace: string;
    width: string;
    willChange: string;
    zIndex: string;
}
```

## Related

- [Elements and attributes](elements-and-attributes.md)
- [elementFromPoint](element-from-point.md)
- [scrollIntoView](scroll-into-view.md)
