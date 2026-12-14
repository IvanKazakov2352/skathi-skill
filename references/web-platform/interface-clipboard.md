# Clipboard

Source: https://skathi.land/web-platform/interface-clipboard/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/clipboard.rs)

## Syntax

```ts
interface Clipboard extends EventTarget {
    readText(): Promise<string>;
    writeText(data: string): Promise<void>;
    read(): Promise<ClipboardItem[]>;
    write(data: ClipboardItem[]): Promise<void>;
}
```
