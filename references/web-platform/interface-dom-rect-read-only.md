# DOMRectReadOnly

Source: https://skathi.land/web-platform/interface-dom-rect-read-only/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/geometry.rs)

## Syntax

```ts
interface DOMRectReadOnly {
    readonly x: number;
    readonly y: number;
    readonly top: number;
    readonly left: number;
    readonly right: number;
    readonly bottom: number;
    readonly width: number;
    readonly height: number;
    toJSON(): object;
}
new DOMRectReadOnly(x?: number, y?: number, width?: number, height?: number): DOMRectReadOnly
```
