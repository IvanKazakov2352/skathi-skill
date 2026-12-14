# DataTransferItemList

Source: https://skathi.land/web-platform/interface-data-transfer-item-list/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface DataTransferItemList extends Iterable<DataTransferItem> {
    readonly length: number;
    readonly [index: number]: DataTransferItem;
    add(data: string, type: string): DataTransferItem | null;
    add(data: File): DataTransferItem | null;
    remove(index: number): void;
    clear(): void;
}
```
