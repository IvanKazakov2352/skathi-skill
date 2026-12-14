# EntryKind

Source: https://skathi.land/std/fs-entry-kind/

- Kind: Type (skathi:fs)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import type { EntryKind } from "skathi:fs";

export type EntryKind = "file" | "directory" | "symlink" | "other";
```
