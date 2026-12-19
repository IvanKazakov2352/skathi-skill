# SQL

> Run tagged SQL queries on a SQLite thread. Await rows, stream batches or group writes in an async transaction.

Source: https://skathi.land/std/sqlite-sql/

- Kind: Class (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)

## Syntax

```ts
import { type SQLConstructor, type SQLOptions, SQL, type SQLTemplate, type TransactionSQL, type Query, type Fragment, type Result } from "skathi:sqlite";

export interface SQLConstructor {
    new (filename?: string, options?: SQLOptions): SQL;
    readonly prototype: SQL;
}

export interface SQLOptions extends Omit<DatabaseOptions, "busyTimeout"> {
    /** Milliseconds to wait for a lock on a SQLite thread. Defaults to 5000. */
    busyTimeout?: number;
}

export interface SQL extends SQLTemplate, AsyncDisposable {
    readonly filename: string;
    /** Use `tx` inside the callback. Outer queries wait up to busyTimeout then reject with SQLITE_BUSY. */
    begin<T>(fn: (tx: TransactionSQL) => Promise<T> | T): Promise<T>;
    begin<T>(mode: TransactionMode, fn: (tx: TransactionSQL) => Promise<T> | T): Promise<T>;
    /** Drains queued work for up to `timeout` seconds, then interrupts outstanding queries. */
    close(options?: {
        timeout?: number;
    }): Promise<void>;
}
new SQL(filename?: string, options?: SQLOptions): SQL

export interface SQLTemplate {
    <R = Row>(strings: TemplateStringsArray, ...values: unknown[]): Query<R>;
    /** An identifier, an IN list or columns and values for INSERT or UPDATE. */
    (value: string | readonly Binding[] | Row | readonly Row[], ...columns: string[]): Fragment;
    /** With bindings, run one statement. Without bindings, run all statements and return the last result. */
    unsafe<R = Row>(sql: string, bindings?: Binding[]): Query<R>;
}

export interface TransactionSQL extends SQLTemplate {
    savepoint<T>(fn: (sp: TransactionSQL) => Promise<T> | T): Promise<T>;
}

export interface Query<R> extends Promise<Result<R>> {
    values(): Query<SQLValue[]>;
    execute(): this;
    /** Interrupts this query only. It rejects with SQLITE_INTERRUPT. */
    cancel(): void;
    /** Holds the connection until the last batch, iterator return or garbage collection. */
    cursor(size: number): AsyncIterable<R[]>;
}

export interface Fragment {
    readonly [Symbol.toStringTag]: "Fragment";
}

export interface Result<R> extends Array<R> {
    readonly count: number;
    readonly command: string;
    readonly affectedRows: number;
    readonly lastInsertRowid: number | bigint | null;
}
```

## Behavior

- Each instance has one connection. It opens on the first operation and uses the same filenames, permissions, encryption and integer options as [Database](sqlite-database.md). The default `busyTimeout` is 5000 ms. Queries run in submission order. JavaScript functions, aggregates and update hooks are available only on Database.
- A tagged template returns a lazy promise. Await it, call `then` or start it immediately with `execute()`. Call `values()` before starting to get arrays instead of objects. The result array carries `count`, `command`, `affectedRows` and `lastInsertRowid`. Call `cancel()` to interrupt that query with `SQLITE_INTERRUPT`.
- Interpolated values become parameters. Use `sql(name)` to quote an identifier, `sql([1, 2])` for an IN list and `sql(row, ...columns)` for INSERT or UPDATE. An array of rows inserts a batch. Only fragments made by SQL expand into query text. Use `sql.unsafe(text, bindings)` for a single statement with positional parameters. With no bindings, `sql.unsafe(text)` runs all statements in order and returns the last result. Use `begin` if the statements must commit together.
- Use `begin(fn)` or `begin(mode, fn)` with deferred, immediate or exclusive mode. Fulfilment commits and rejection rolls back. Use the callback's `tx` throughout. An outer query waits for the connection and rejects with `SQLITE_BUSY` after `busyTimeout`. Inside `tx.savepoint(fn)`, use the nested handle. Catch its rejection to continue the transaction.
- A cursor steps up to the requested number of rows per batch. It holds the connection until exhausted, returned or collected. Finish the loop or call `return()` before awaiting another query on the same connection. Otherwise that query rejects with `SQLITE_BUSY` after `busyTimeout`.
- Use `await using` or `await sql.close()` to drain work and close. A `timeout` in seconds interrupts outstanding work at the deadline. While a transaction callback is pending, closing without a timeout rejects with TypeError.

## Examples

### Insert and read notes in batches

```ts
import { SQL } from "skathi:sqlite";

await using sql = new SQL("notes.db");
await sql`CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, title TEXT)`;
await sql.begin("immediate", async tx => {
  const notes = [{ title: "Read later" }, { title: "Archive" }];
  await tx`INSERT INTO notes ${tx(notes, "title")}`;
});

const query = sql`SELECT title FROM ${sql("notes")} WHERE id IN ${sql([1, 2])}`;
for await (const batch of query.cursor(100)) {
  for (const row of batch) console.log(row.title);
}
```
