# HTMLElement

Source: https://skathi.land/web-platform/interface-html-element/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/dom.rs)

## Syntax

```ts
interface HTMLElement extends Element {
}
new HTMLElement(): HTMLElement
interface HTMLElement extends Element {
    readonly style: CSSStyleDeclaration;
    readonly dataset: DOMStringMap;
    hidden: boolean;
    inert: boolean;
    autofocus: boolean;
    title: string;
    lang: string;
    accessKey: string;
    tabIndex: number;
    readonly offsetWidth: number;
    readonly offsetHeight: number;
    /** Measured from the WINDOW, not from `offsetParent`. */
    readonly offsetTop: number;
    readonly offsetLeft: number;
    readonly offsetParent: Element | null;
    focus(options?: FocusOptions): void;
    blur(): void;
    click(): void;
    cloneNode(deep?: boolean): HTMLElement;
    addEventListener<K extends keyof GlobalEventHandlersEventMap>(type: K, listener: (ev: GlobalEventHandlersEventMap[K]) => unknown, options?: boolean | AddEventListenerOptions): void;
    addEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | AddEventListenerOptions): void;
    removeEventListener<K extends keyof GlobalEventHandlersEventMap>(type: K, listener: (ev: GlobalEventHandlersEventMap[K]) => unknown, options?: boolean | EventListenerOptions): void;
    removeEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | EventListenerOptions): void;
}
```

## Types

### AddEventListenerOptions

```ts
interface AddEventListenerOptions extends EventListenerOptions {
    once?: boolean;
    passive?: boolean;
    signal?: AbortSignal;
}
```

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

### EventListenerOptions

```ts
interface EventListenerOptions {
    capture?: boolean;
}
```

### FocusOptions

```ts
interface FocusOptions {
    preventScroll?: boolean;
}
```

### GlobalEventHandlersEventMap

```ts
interface GlobalEventHandlersEventMap {
    abort: Event;
    animationcancel: AnimationEvent;
    animationend: AnimationEvent;
    animationiteration: AnimationEvent;
    animationstart: AnimationEvent;
    auxclick: MouseEvent;
    beforeinput: InputEvent;
    blur: FocusEvent;
    change: Event;
    click: MouseEvent;
    compositionend: CompositionEvent;
    compositionstart: CompositionEvent;
    compositionupdate: CompositionEvent;
    contextmenu: MouseEvent;
    dblclick: MouseEvent;
    drag: DragEvent;
    dragend: DragEvent;
    dragenter: DragEvent;
    dragleave: DragEvent;
    dragover: DragEvent;
    dragstart: DragEvent;
    drop: DragEvent;
    error: ErrorEvent;
    focus: FocusEvent;
    gesturestart: GestureEvent;
    gesturechange: GestureEvent;
    gestureend: GestureEvent;
    focusin: FocusEvent;
    focusout: FocusEvent;
    gotpointercapture: PointerEvent;
    input: Event;
    keydown: KeyboardEvent;
    keypress: KeyboardEvent;
    keyup: KeyboardEvent;
    menukeydown: KeyboardEvent;
    load: Event;
    lostpointercapture: PointerEvent;
    mousedown: MouseEvent;
    mouseenter: MouseEvent;
    mouseleave: MouseEvent;
    mousemove: MouseEvent;
    mouseout: MouseEvent;
    mouseover: MouseEvent;
    mouseup: MouseEvent;
    pointercancel: PointerEvent;
    pointerdown: PointerEvent;
    pointerenter: PointerEvent;
    pointerleave: PointerEvent;
    pointermove: PointerEvent;
    pointerout: PointerEvent;
    pointerover: PointerEvent;
    pointerup: PointerEvent;
    reset: Event;
    resize: Event;
    scroll: Event;
    scrollend: Event;
    select: Event;
    /** Skathi: before `<input type=color>` shows its picker; `preventDefault()` keeps it closed. */
    showpicker: Event;
    submit: Event;
    surfacedisplaychange: SkSurfaceDisplayEvent;
    surfacelost: SkSurfaceEvent;
    surfaceready: SkSurfaceEvent;
    surfaceresize: SkSurfaceEvent;
    transitioncancel: TransitionEvent;
    transitionend: TransitionEvent;
    transitionrun: TransitionEvent;
    transitionstart: TransitionEvent;
    wheel: WheelEvent;
}
```
