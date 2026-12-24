# CanvasPattern

Source: https://skathi.land/web-platform/interface-canvas-pattern/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/canvas2d/context.rs)

## Syntax

```ts
interface CanvasPattern {
    setTransform(transform?: DOMMatrix2DInit): void;
}
```

## Types

### DOMMatrix2DInit

```ts
type DOMMatrix2DInit = {
    a: number;
    b?: number;
    c?: number;
    d?: number;
    e?: number;
    f?: number;
} | {
    m11: number;
    m12?: number;
    m21?: number;
    m22?: number;
    m41?: number;
    m42?: number;
};
```
