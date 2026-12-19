# Statement

> Bind parameters and read one row, all rows, arrays of values or a synchronous iterator.

Source: https://skathi.land/std/sqlite-statement/

- Kind: Class (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/sqlite/statement.rs)

## Syntax

```ts
import { Statement, type SQLValue, type Binding, type NamedBindings, type Bindings, type Row, type ColumnType } from "skathi:sqlite";

export interface Statement<R = Row, P extends Bindings = Bindings> extends Disposable, Iterable<R> {
    all(...params: P): R[];
    /** The first row or `null`; it steps once and resets. */
    get(...params: P): R | null;
    run(...params: P): Changes;
    values(...params: P): SQLValue[][];
    /**
     * One cursor per statement. Running it again inside the loop makes the loop throw at its next row.
     * Until the iterator ends or `return()` is called, it keeps a read transaction open.
     */
    iterate(...params: P): IterableIterator<R>;
    /** Rows get `cls.prototype` and own properties per column; the constructor is not called. */
    as<C extends object>(cls: abstract new (...args: never[]) => C): Statement<C, P>;
    safeIntegers(enabled: boolean): this;
    safeIntegers(): boolean;
    readonly columnNames: readonly string[];
    readonly declaredTypes: readonly (string | null)[];
    /** The storage classes of the last row stepped; `null` before the first. */
    readonly columnTypes: readonly (ColumnType | null)[] | null;
    readonly paramsCount: number;
    readonly readonly: boolean;
    readonly isFinalized: boolean;
    /** The SQL with the last bound values; `""` once finalized. */
    toString(): string;
    finalize(): void;
    [Symbol.dispose](): void;
}
new Statement(): Statement

export type SQLValue = string | number | bigint | Uint8Array | null;

export type Binding = SQLValue | boolean | undefined | ArrayBuffer | ArrayBufferView | NativeBuffer;

export type NamedBindings = Readonly<Record<string, Binding>>;

export type Bindings = Binding[] | [
    NamedBindings
];

export type Row = Record<string, SQLValue>;

export type ColumnType = "INTEGER" | "REAL" | "TEXT" | "BLOB" | "NULL";
```

## Behavior

- Supply positional arguments or one plain object. A key `id` matches `$id`, `:id` or `@id`. Prefixed keys work too. Extra keys are ignored. Strict mode is on by default and rejects missing names and incorrect argument counts.
- Booleans bind as 1 or 0, and `undefined` binds as NULL. Safe integers bind as INTEGER except negative zero. Other numbers bind as REAL. A bigint must fit in a signed 64-bit integer. Convert a Date with `toISOString()` or `getTime()`. Buffer sources and NativeBuffer bind a copy. BLOB results are fresh Uint8Arrays.
- `get()` returns null for no row. Duplicate names keep the last column. `as(Class)` uses its prototype without calling its constructor. `columnTypes` describes the last row stepped, and is null before one is read.
- A statement has one cursor. Running it again invalidates a previous iterator. Leaving a loop calls `return()`. An abandoned iterator can hold a read transaction until collection, finalization or close.
- Enable `safeIntegers` on a connection or statement to read all INTEGERs as bigint. Otherwise a value outside the safe integer range throws RangeError. A large `lastInsertRowid` is always returned as bigint.

## Examples

### Bind a named parameter

```ts
import { Database } from "skathi:sqlite";

using db = new Database("notes.db");
using find = db.prepare("SELECT title FROM notes WHERE id = $id");
const row = find.get({ id: 5 });
```
