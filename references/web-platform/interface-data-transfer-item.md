# DataTransferItem

Source: https://skathi.land/web-platform/interface-data-transfer-item/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface DataTransferItem {
    readonly kind: "string" | "file" | "";
    readonly type: string;
    getAsString(callback: ((data: string) => void) | null): void;
    getAsFile(): File | null;
    webkitGetAsEntry(): FileSystemEntry | null;
    getAsFileSystemHandle?(): Promise<FileSystemHandle | null>;
}
```
