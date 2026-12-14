# FieldType

> What a field of a struct holds: a scalar, another struct, or `[type, count]` for an array.

Source: https://skathi.land/std/ffi-field-type/

- Kind: Type (skathi:ffi)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)

## Syntax

```ts
import type { FieldType } from "skathi:ffi";

export type FieldType = "bool" | Small | Wide | "f32" | "f64" | "pointer" | StructType | readonly [
    FieldType,
    number
];
```
