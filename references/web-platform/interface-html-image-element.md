# HTMLImageElement

Source: https://skathi.land/web-platform/interface-html-image-element/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/image.rs)

## Syntax

```ts
interface HTMLImageElement extends HTMLElement {
    src: string;
    readonly currentSrc: string;
    alt: string;
    isMap: boolean;
    loading: string;
    referrerPolicy: string;
    readonly complete: boolean;
    readonly naturalWidth: number;
    readonly naturalHeight: number;
    onload: ((ev: Event) => unknown) | null;
    onerror: ((ev: Event) => unknown) | null;
    decode(): Promise<void>;
}
new HTMLImageElement(width?: number, height?: number): HTMLImageElement
```
