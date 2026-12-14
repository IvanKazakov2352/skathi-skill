# IDBKeyRange

Source: https://skathi.land/web-platform/interface-idb-key-range/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/indexeddb/factory.rs)

## Syntax

```ts
interface IDBKeyRange {
    readonly lower: IDBValidKey | undefined;
    readonly upper: IDBValidKey | undefined;
    readonly lowerOpen: boolean;
    readonly upperOpen: boolean;
    includes(key: IDBValidKey): boolean;
}
IDBKeyRange.only(value: IDBValidKey): IDBKeyRange
IDBKeyRange.lowerBound(lower: IDBValidKey, open?: boolean): IDBKeyRange
IDBKeyRange.upperBound(upper: IDBValidKey, open?: boolean): IDBKeyRange
IDBKeyRange.bound(lower: IDBValidKey, upper: IDBValidKey, lowerOpen?: boolean, upperOpen?: boolean): IDBKeyRange
```

## Types

### IDBValidKey

```ts
type IDBValidKey = number | string | Date | ArrayBuffer | ArrayBufferView | IDBValidKey[];
```
