# IDBRequest

Source: https://skathi.land/web-platform/interface-idb-request/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/indexeddb/factory.rs)

## Syntax

```ts
interface IDBRequest<T = unknown> extends EventTarget {
    readonly result: T;
    readonly error: DOMException | null;
    readonly readyState: "pending" | "done";
    readonly source: IDBObjectStore | IDBIndex | IDBCursor | null;
    readonly transaction: IDBTransaction | null;
    onsuccess: ((ev: Event) => unknown) | null;
    onerror: ((ev: Event) => unknown) | null;
}
```
