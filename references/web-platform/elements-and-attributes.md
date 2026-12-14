# Elements and attributes

> The document tree: elements, their attributes and the methods to create, find and change them.

Source: https://skathi.land/web-platform/elements-and-attributes/

- Kind: API (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element

## Behavior

- The DOM is Skathi's element tree, rendered natively.

## Examples

### Handle clicks for a whole list with one listener

```vue
<script setup lang="ts">
defineProps<{ files: { id: string; name: string }[] }>();
const emit = defineEmits<{ open: [id: string] }>();

function onClick(e: MouseEvent) {
  const row = (e.target as HTMLElement).closest<HTMLElement>("[data-file-id]");
  if (row) emit("open", row.dataset.fileId!);
}
</script>

<template>
  <ul class="file-list" @click="onClick">
    <li v-for="file in files" :key="file.id" :data-file-id="file.id">{{ file.name }}</li>
  </ul>
</template>
```

### Toggle an expanded state on a disclosure button

```ts
export function toggleSection(button: HTMLButtonElement) {
  const open = button.getAttribute("aria-expanded") !== "true";
  button.setAttribute("aria-expanded", String(open));
  button.classList.toggle("is-open", open);
  const panel = document.getElementById(button.getAttribute("aria-controls")!);
  panel?.toggleAttribute("hidden", !open);
}
```

## Edge cases

- `querySelector`, `closest` and `matches` with a selector the engine cannot run, such as `:has()` or a pseudo-element, match nothing and log an advisory instead of throwing.
- `getBoundingClientRect()` is where the box was drawn, including `transform`s on it and its ancestors; `offsetWidth` and `clientWidth` are the layout box before transforms.
- For an element that was already painted, these reads answer from the last drawn frame and do not force a layout: right after a change in the same handler they still give the old size. Read in `requestAnimationFrame` or a `ResizeObserver` callback to see the new one.
- An element mounted during a mouse or keyboard event has no size yet: its rect reads `0` and `sk dev` logs an advisory. Measure it in `requestAnimationFrame` or a `ResizeObserver` callback.

## Types

### ChildNode

```ts
interface ChildNode extends Node {
    after(...nodes: (Node | string)[]): void;
    before(...nodes: (Node | string)[]): void;
    remove(): void;
    replaceWith(...nodes: (Node | string)[]): void;
}
```

### DOMRect

```ts
interface DOMRect extends DOMRectReadOnly {
    x: number;
    y: number;
    width: number;
    height: number;
}
new DOMRect(x?: number, y?: number, width?: number, height?: number): DOMRect
```

### DOMRectList

```ts
interface DOMRectList extends Iterable<DOMRect> {
    readonly length: number;
    item(index: number): DOMRect | null;
    readonly [index: number]: DOMRect;
}
new DOMRectList(): DOMRectList
```

### DOMTokenList

```ts
interface DOMTokenList extends Iterable<string> {
    value: string;
    readonly length: number;
    item(index: number): string | null;
    contains(token: string): boolean;
    add(...tokens: string[]): void;
    remove(...tokens: string[]): void;
    toggle(token: string, force?: boolean): boolean;
    replace(token: string, newToken: string): boolean;
    supports(token: string): boolean;
}
new DOMTokenList(): DOMTokenList
```

### Document

Its tree entry points are installed by `runtime.ts`; env.d.ts types them.

```ts
interface Document extends Node {
    readonly documentElement: HTMLElement;
    title: string;
}
interface Document {
    readonly documentElement: HTMLElement;
    readonly body: HTMLElement;
    readonly activeElement: Element | null;
    readonly fonts: FontFaceSet;
    startViewTransition(callbackOptions?: ViewTransitionUpdateCallback | StartViewTransitionOptions): ViewTransition;
    readonly activeViewTransition: ViewTransition | null;
    readonly fullscreenEnabled: boolean;
    readonly fullscreenElement: Element | null;
    exitFullscreen(): Promise<void>;
    readonly pointerLockElement: Element | null;
    exitPointerLock(): void;
    hasFocus(): boolean;
    /** `"hidden"` while the main window is minimized, hidden, on another virtual desktop or covered by other windows. */
    readonly visibilityState: "visible" | "hidden";
    readonly hidden: boolean;
    /** Inert, and returns `false`, as a browser does when a command cannot be executed; use `navigator.clipboard`. */
    execCommand(commandId: string): boolean;
    getElementById(elementId: string): HTMLElement | null;
    getElementsByName(elementName: string): NodeListOf<HTMLElement>;
    getElementsByClassName(classNames: string): HTMLCollectionOf<Element>;
    getElementsByTagName<K extends keyof HTMLElementTagNameMap>(qualifiedName: K): HTMLCollectionOf<HTMLElementTagNameMap[K]>;
    getElementsByTagName(qualifiedName: string): HTMLCollectionOf<Element>;
    createElement<K extends keyof HTMLElementTagNameMap>(tagName: K): HTMLElementTagNameMap[K];
    createElement(tagName: string): HTMLElement;
    createElementNS(namespaceURI: string | null, qualifiedName: string): Element;
    createTextNode(data: string): Text;
    createComment(data: string): Comment;
    addEventListener<K extends keyof DocumentEventMap>(type: K, listener: (ev: DocumentEventMap[K]) => unknown, options?: boolean | AddEventListenerOptions): void;
    addEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | AddEventListenerOptions): void;
    removeEventListener<K extends keyof DocumentEventMap>(type: K, listener: (ev: DocumentEventMap[K]) => unknown, options?: boolean | EventListenerOptions): void;
    removeEventListener(type: string, listener: ((ev: Event) => unknown) | null, options?: boolean | EventListenerOptions): void;
}
// The tree half of Document: in the web it is a mixin, here the members merge in.
interface Document extends ParentNode {
}
new Document(): Document
```

### FullscreenOptions

```ts
interface FullscreenOptions {
    navigationUI?: "auto" | "hide" | "show";
}
```

### HTMLCollectionOf

```ts
interface HTMLCollectionOf<T extends Element> extends HTMLCollection, Iterable<T> {
    item(index: number): T | null;
    namedItem(name: string): T | null;
    readonly [index: number]: T;
    [Symbol.iterator](): IterableIterator<T>;
}
```

### HTMLElementTagNameMap

```ts
interface HTMLElementTagNameMap {
    a: HTMLAnchorElement;
    abbr: HTMLElement;
    address: HTMLElement;
    area: HTMLAreaElement;
    article: HTMLElement;
    aside: HTMLElement;
    audio: HTMLAudioElement;
    b: HTMLElement;
    base: HTMLBaseElement;
    bdi: HTMLElement;
    bdo: HTMLElement;
    blockquote: HTMLQuoteElement;
    body: HTMLBodyElement;
    br: HTMLBRElement;
    button: HTMLButtonElement;
    canvas: HTMLCanvasElement;
    caption: HTMLTableCaptionElement;
    cite: HTMLElement;
    code: HTMLElement;
    col: HTMLTableColElement;
    colgroup: HTMLTableColElement;
    data: HTMLDataElement;
    datalist: HTMLDataListElement;
    dd: HTMLElement;
    del: HTMLModElement;
    details: HTMLDetailsElement;
    dfn: HTMLElement;
    dialog: HTMLDialogElement;
    div: HTMLDivElement;
    dl: HTMLDListElement;
    dt: HTMLElement;
    em: HTMLElement;
    embed: HTMLEmbedElement;
    fieldset: HTMLFieldSetElement;
    figcaption: HTMLElement;
    figure: HTMLElement;
    footer: HTMLElement;
    form: HTMLFormElement;
    h1: HTMLHeadingElement;
    h2: HTMLHeadingElement;
    h3: HTMLHeadingElement;
    h4: HTMLHeadingElement;
    h5: HTMLHeadingElement;
    h6: HTMLHeadingElement;
    head: HTMLHeadElement;
    header: HTMLElement;
    hgroup: HTMLElement;
    hr: HTMLHRElement;
    html: HTMLHtmlElement;
    i: HTMLElement;
    iframe: HTMLIFrameElement;
    img: HTMLImageElement;
    input: HTMLInputElement;
    ins: HTMLModElement;
    kbd: HTMLElement;
    label: HTMLLabelElement;
    legend: HTMLLegendElement;
    li: HTMLLIElement;
    link: HTMLLinkElement;
    lottie: HTMLElement;
    main: HTMLElement;
    map: HTMLMapElement;
    mark: HTMLElement;
    menu: HTMLMenuElement;
    meta: HTMLMetaElement;
    meter: HTMLMeterElement;
    nav: HTMLElement;
    object: HTMLObjectElement;
    ol: HTMLOListElement;
    optgroup: HTMLOptGroupElement;
    option: HTMLOptionElement;
    output: HTMLOutputElement;
    p: HTMLParagraphElement;
    picture: HTMLPictureElement;
    pre: HTMLPreElement;
    progress: HTMLProgressElement;
    q: HTMLQuoteElement;
    s: HTMLElement;
    samp: HTMLElement;
    script: HTMLScriptElement;
    section: HTMLElement;
    select: HTMLSelectElement;
    "sk-editor": SkEditorElement;
    "sk-sticker": HTMLElement;
    "sk-surface": HTMLElement;
    slot: HTMLSlotElement;
    small: HTMLElement;
    source: HTMLSourceElement;
    span: HTMLSpanElement;
    strong: HTMLElement;
    style: HTMLStyleElement;
    sub: HTMLElement;
    summary: HTMLElement;
    sup: HTMLElement;
    table: HTMLTableElement;
    tbody: HTMLTableSectionElement;
    td: HTMLTableCellElement;
    template: HTMLTemplateElement;
    textarea: HTMLTextAreaElement;
    tfoot: HTMLTableSectionElement;
    th: HTMLTableCellElement;
    thead: HTMLTableSectionElement;
    time: HTMLTimeElement;
    title: HTMLTitleElement;
    tr: HTMLTableRowElement;
    track: HTMLTrackElement;
    u: HTMLElement;
    ul: HTMLUListElement;
    var: HTMLElement;
    video: HTMLVideoElement;
}
```

### Keyframe

```ts
interface Keyframe {
    offset?: number | null;
    easing?: string;
    composite?: "replace" | "add" | "accumulate" | "auto";
    [property: string]: string | number | null | undefined;
}
```

### KeyframeAnimationOptions

```ts
interface KeyframeAnimationOptions {
    id?: string;
    duration?: number;
    easing?: string;
    delay?: number;
    endDelay?: number;
    iterations?: number;
    iterationStart?: number;
    direction?: "normal" | "reverse" | "alternate" | "alternate-reverse";
    fill?: "none" | "forwards" | "backwards" | "both" | "auto";
}
```

### Node

```ts
// Real classes; `runtime.ts` installs the DOM surface on their prototypes, and env.d.ts types it.
interface Node extends EventTarget {
}
interface Node extends EventTarget {
    readonly nodeType: number;
    readonly nodeName: string;
    readonly isConnected: boolean;
    readonly ownerDocument: Document | null;
    readonly parentNode: ParentNode | null;
    readonly parentElement: HTMLElement | null;
    readonly firstChild: ChildNode | null;
    readonly lastChild: ChildNode | null;
    readonly nextSibling: ChildNode | null;
    readonly previousSibling: ChildNode | null;
    readonly childNodes: NodeListOf<ChildNode>;
    textContent: string | null;
    appendChild<T extends Node>(node: T): T;
    insertBefore<T extends Node>(node: T, child: Node | null): T;
    removeChild<T extends Node>(child: T): T;
    replaceChild<T extends Node>(node: Node, child: T): T;
    cloneNode(deep?: boolean): Node;
    contains(other: Node | null): boolean;
    hasChildNodes(): boolean;
    getRootNode(): Node;
    readonly ELEMENT_NODE: 1;
    readonly TEXT_NODE: 3;
    readonly COMMENT_NODE: 8;
    readonly DOCUMENT_NODE: 9;
}
new Node(): Node
readonly Node.ELEMENT_NODE: 1
readonly Node.TEXT_NODE: 3
readonly Node.COMMENT_NODE: 8
readonly Node.DOCUMENT_NODE: 9
```

### ParentNode

```ts
interface ParentNode extends Node {
    readonly children: HTMLCollection;
    readonly childElementCount: number;
    readonly firstElementChild: Element | null;
    readonly lastElementChild: Element | null;
    append(...nodes: (Node | string)[]): void;
    prepend(...nodes: (Node | string)[]): void;
    replaceChildren(...nodes: (Node | string)[]): void;
    querySelector<K extends keyof HTMLElementTagNameMap>(selectors: K): HTMLElementTagNameMap[K] | null;
    querySelector<E extends Element = Element>(selectors: string): E | null;
    querySelectorAll<K extends keyof HTMLElementTagNameMap>(selectors: K): NodeListOf<HTMLElementTagNameMap[K]>;
    querySelectorAll<E extends Element = Element>(selectors: string): NodeListOf<E>;
}
```

### PointerLockOptions

```ts
interface PointerLockOptions {
    unadjustedMovement?: boolean;
}
```

### PropertyIndexedKeyframes

```ts
interface PropertyIndexedKeyframes {
    offset?: number | (number | null)[];
    easing?: string | string[];
    composite?: string | string[];
    [property: string]: string | string[] | number | null | (number | null)[] | undefined;
}
```

### ScrollIntoViewOptions

```ts
interface ScrollIntoViewOptions extends ScrollOptions {
    block?: ScrollLogicalPosition;
    inline?: ScrollLogicalPosition;
}
```

### ScrollToOptions

```ts
interface ScrollToOptions extends ScrollOptions {
    left?: number;
    top?: number;
}
```

## Related

- [getComputedStyle](get-computed-style.md)
- [elementFromPoint](element-from-point.md)
- [scrollIntoView](scroll-into-view.md)
