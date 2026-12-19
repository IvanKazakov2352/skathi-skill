# Database.transaction

> Commit synchronous work together or roll it back when a callback throws.

Source: https://skathi.land/std/sqlite-transaction/

- Kind: Function (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)

## Syntax

```ts
import { type TransactionMode, type Transaction, type TransactionScope } from "skathi:sqlite";

export type TransactionMode = "deferred" | "immediate" | "exclusive";

export interface Transaction<A extends unknown[], T> {
    (...args: A): T;
    deferred(...args: A): T;
    immediate(...args: A): T;
    exclusive(...args: A): T;
}

export interface TransactionScope extends Disposable {
    readonly active: boolean;
    commit(): void;
    rollback(): void;
}
```

## Behavior

- `db.transaction(fn)` makes a callable with deferred, immediate and exclusive variants. Immediate takes the write lock before reading. Returning a thenable rolls back and throws TypeError.
- `using tx = db.begin(mode?)` rolls back on disposal unless you call `tx.commit()`. Nested scopes and callbacks use savepoints. Finish the innermost scope first.

## Examples

### Insert a batch with a write lock

```ts
import { Database } from "skathi:sqlite";

using db = new Database("notes.db");
const insert = db.prepare("INSERT INTO notes(title) VALUES (?)");
const add = db.transaction((titles: string[]) => {
  for (const title of titles) insert.run(title);
});
add.immediate(["Read later", "Archive"]);
```
