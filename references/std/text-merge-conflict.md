# MergeConflict

> Line ranges, from 0, the end not included; `at` is the line of `<<<<<<<` in `text`.

Source: https://skathi.land/std/text-merge-conflict/

- Kind: Type (skathi:text)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import type { MergeConflict } from "skathi:text";

export interface MergeConflict {
    base: [
        number,
        number
    ];
    ours: [
        number,
        number
    ];
    theirs: [
        number,
        number
    ];
    at: number;
}
```
