# SVGElement

Source: https://skathi.land/web-platform/interface-svg-element/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/dom.rs)

## Syntax

```ts
interface SVGElement extends Element {
    readonly style: CSSStyleDeclaration;
    readonly dataset: DOMStringMap;
    tabIndex: number;
    focus(options?: FocusOptions): void;
    blur(): void;
}
new SVGElement(): SVGElement
```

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

### DOMStringMap

```ts
interface DOMStringMap {
    [name: string]: string | undefined;
}
```

### FocusOptions

```ts
interface FocusOptions {
    preventScroll?: boolean;
}
```
