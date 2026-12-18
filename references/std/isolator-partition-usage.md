# PartitionUsage

> Bytes on disk for each kind of partition data.

Source: https://skathi.land/std/isolator-partition-usage/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { PartitionUsage } from "skathi:isolator";

export interface PartitionUsage {
    cookies: number;
    local: number;
    indexedDB: number;
    cache: number;
}
```
