# Database.function

> Register scalar, aggregate and window functions or observe changes to rows.

Source: https://skathi.land/std/sqlite-functions/

- Kind: Function (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)

## Syntax

```ts
import { type FunctionOptions, type AggregateOptions, type UpdateHook } from "skathi:sqlite";

export interface FunctionOptions {
    /** Any number of arguments, rather than `fn.length`. */
    varargs?: boolean;
    /** Same inputs always produce the same output. */
    deterministic?: boolean;
    /** Safe for use by a database schema even with trusted_schema off. */
    innocuous?: boolean;
    /** Not callable from views, triggers, CHECK constraints or generated columns. */
    directOnly?: boolean;
    /** INTEGER arguments as `bigint`. Default: the database's setting. */
    safeIntegers?: boolean;
}

export interface AggregateOptions<Acc> extends FunctionOptions {
    /** The accumulator, or a function that makes one per group. Default `null`. */
    start?: Acc | (() => Acc);
    /** The next accumulator; `undefined` keeps the current one. */
    step(acc: Acc, ...args: SQLValue[]): Acc | undefined;
    /** Undoes `step` for a row leaving the window: makes it a window function. */
    inverse?(acc: Acc, ...args: SQLValue[]): Acc | undefined;
    /** The result. Default: the accumulator. */
    result?(acc: Acc): Binding;
}

export type UpdateHook = (this: Database, database: Database, table: string, rowid: number | bigint, schema: string) => void;
```

## Behavior

- Connections start with defensive mode on and `trusted_schema` off. Mark a scalar, aggregate or window function `innocuous: true` only if a database file can safely call it from its schema. It must have no side effects and reveal no private data. Expression indexes also require `deterministic: true`.
- Use `db.function(name, options?, fn)`. The callback's declared length determines the argument count unless `varargs` is true. Set `deterministic` for a function suitable for an index and `directOnly` to prevent calls from schema objects.
- For `db.aggregate(name, options)`, make a fresh accumulator per group with `start()`. Return the next accumulator from `step` or mutate it and return undefined. Add `inverse` to remove a row leaving a window. `result` converts the accumulator to a SQLite value.
- Set `onInsert`, `onUpdate` or `onDelete` to observe a change before commit. Hooks can miss WITHOUT ROWID tables and whole-table deletes. Hook errors go to reportError and the statement continues. A callback cannot use the same connection while it is executing.

## Examples

### Use a deterministic function in SQL

```ts
import { Database } from "skathi:sqlite";

using db = new Database();
db.function("slug", { deterministic: true, innocuous: true }, value => String(value).toLowerCase().replaceAll(" ", "-"));
db.run("CREATE TABLE notes(title TEXT); CREATE INDEX slug_idx ON notes(slug(title))");
const row = db.query("SELECT slug(?) AS slug").get("Read later");
```
