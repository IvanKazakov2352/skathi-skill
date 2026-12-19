# Database

> Open a connection, run SQL, or copy a database. Dispose it to finalize its statements and roll back unfinished writes.

Source: https://skathi.land/std/sqlite-database/

- Kind: Class (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)

## Syntax

```ts
import { type DatabaseConstructor, type DatabaseOptions, Database, type BackupOptions, type Changes } from "skathi:sqlite";

export interface DatabaseConstructor {
    /**
     * `":memory:"`, `""` or no argument: private, in memory. A relative path is under `dirs.data`.
     * A `file:` URI takes `mode=ro|rw|rwc|memory` and `immutable=1` and nothing else. A file this
     * call creates (read-write, not in memory) starts in WAL mode.
     */
    new (filename?: string, options?: DatabaseOptions): Database;
    /** In memory, a copy of `bytes`. */
    deserialize(bytes: BufferSource | NativeBuffer, options?: Pick<DatabaseOptions, "readonly" | "strict" | "safeIntegers">): Database;
    readonly MAX_QUERY_CACHE_SIZE: number;
    readonly prototype: Database;
}

export interface DatabaseOptions {
    /** Default `false`. An explicit `create: true` with it is a `TypeError`. */
    readonly?: boolean;
    /** Makes the file when missing. Default `true`, except with `readonly`; `false` and missing throws `SQLITE_CANTOPEN`. */
    create?: boolean;
    /** Missing named parameters and wrong positional counts throw. Default `true`. */
    strict?: boolean;
    /** INTEGER columns read as `bigint`. Default `false`. */
    safeIntegers?: boolean;
    /** Milliseconds to wait on another connection's lock before `SQLITE_BUSY`. Default 0. */
    busyTimeout?: number;
    /** Whole-file ChaCha20-Poly1305 under this 32-byte key, the WAL included. */
    key?: Uint8Array;
}

export interface Database extends Disposable {
    /** The absolute path opened, or `""` in memory. */
    readonly filename: string;
    readonly readonly: boolean;
    readonly inTransaction: boolean;
    /** Compiled once and kept, up to `MAX_QUERY_CACHE_SIZE` (20) SQL strings; SQL over 64 KiB is not kept. */
    query<R = Row, P extends Bindings = Bindings>(sql: string): Statement<R, P>;
    prepare<R = Row, P extends Bindings = Bindings>(sql: string): Statement<R, P>;
    /** Without bindings, every statement in `sql` runs and the first error throws; with bindings, one statement. */
    run(sql: string, ...bindings: Bindings): Changes;
    exec(sql: string, ...bindings: Bindings): Changes;
    transaction<A extends unknown[], T>(fn: (...args: A) => T): Transaction<A, T>;
    begin(mode?: TransactionMode): TransactionScope;
    /** Replaces a function of the same name and arity, a built-in one too. */
    function(name: string, fn: (...args: SQLValue[]) => Binding): this;
    function(name: string, options: FunctionOptions, fn: (...args: SQLValue[]) => Binding): this;
    aggregate<Acc>(name: string, options: AggregateOptions<Acc>): this;
    /** Not called for `WITHOUT ROWID` tables or for `DELETE` without `WHERE` on a table with no triggers. */
    onInsert: UpdateHook | null;
    onUpdate: UpdateHook | null;
    onDelete: UpdateHook | null;
    /** The database's bytes, decrypted when it has a `key`; `schema` defaults to `"main"`. */
    serialize(schema?: string): Uint8Array;
    /** A copy into a file, made on a SQLite thread over connections of its own. */
    backup(destination: string, options?: BackupOptions): Promise<void>;
    /**
     * Re-encrypts under a new 32-byte key, or decrypts with `null`. A `TypeError` inside a transaction.
     * A WAL database leaves WAL for the call, so another connection on the file makes it throw `SQLITE_BUSY`.
     */
    rekey(key: Uint8Array | null): void;
    /** Always throws `NotSupportedError`. */
    loadExtension(path: string, entryPoint?: string): never;
    clearQueryCache(): void;
    /** Finalizes every statement and closes; a second close does nothing. `throwOnError` throws what SQLite reports. */
    close(throwOnError?: boolean): void;
    /** `close(true)`. */
    [Symbol.dispose](): void;
}
new Database(filename?: string, options?: DatabaseOptions): Database
/** In memory, a copy of `bytes`. */
Database.deserialize(bytes: BufferSource | NativeBuffer, options?: Pick<DatabaseOptions, "readonly" | "strict" | "safeIntegers">): Database
readonly Database.MAX_QUERY_CACHE_SIZE: number

export interface BackupOptions {
    /** Pages per step; 0 copies all in one step. Default 0. */
    pagesPerStep?: number;
    /** After each step. */
    onProgress?: (remaining: number, total: number) => void;
    /** Aborting rolls the destination back to what it was. */
    signal?: AbortSignal;
    /**
     * The destination's key. Required when the source has a `key`; `null` writes plaintext on
     * purpose. Without a source key, a `Uint8Array` encrypts the copy.
     */
    key?: Uint8Array | null;
}

export interface Changes {
    /** Rows changed by the statement itself; triggers and foreign-key actions are not counted. */
    readonly changes: number;
    /** A `bigint` with `safeIntegers`, or whenever it is beyond ±2^53. */
    readonly lastInsertRowid: number | bigint;
}
```

## Behavior

- Omit the name or use `":memory:"` or `""` for private memory. A relative path starts under [dirs.data](fs-dirs.md). The same rule applies to `ATTACH`, `VACUUM INTO` and backup paths. A `file:` name may be `file:path`, `file:///path` or `file://localhost/path`, with `%XX` escapes, and accepts only `mode=ro|rw|rwc|memory` and `immutable=1`. Only use immutable for a file that cannot change.
- The app's own folders are available automatically. Elsewhere grant [permissions.fs](../sk-config.md#permissions) read or write access. Host storage stays private. A read-only grant opens the database read-only. For a WAL file the shared-memory file must already exist, or open an unchanging copy with `immutable=1`. SQLite opens that `-shm` file beside the database itself, outside the grant check.
- With no bindings, `run` and `exec` run all statements until the first error. With bindings they run one. `query` caches the 20 most recently used SQL strings of up to 64 KiB. `prepare` always returns a new statement. `clearQueryCache()` drops the cache's references.
- Pass a 32-byte `Uint8Array` as `key` to encrypt the database and WAL with ChaCha20-Poly1305. Keep the key separately. Keyed connections keep temporary tables in memory. Outside a transaction, `rekey(bytes)` changes the key and `rekey(null)` decrypts. Close other connections first because SQLite must leave WAL mode during the change. Keys change only through `key` and `rekey`: SQL that sets `PRAGMA key` or `rekey`, or attaches with `KEY`, fails. An attached database uses the main database's key.
- `serialize(schema?)` returns **plaintext**, even for an encrypted file. `Database.deserialize(bytes, options?)` makes a private memory copy. `backup(path, options?)` uses separate connections on a background thread. A memory source is serialized on the caller first. For an encrypted source specify a destination key, or explicitly pass `key: null` for plaintext. A copy that adds or removes encryption holds the whole database in memory, about twice its size. Aborting before the last step rolls back the copy.
- `close()` is repeatable. `close(true)` reports close errors and is what `using` calls. Close connections in a hot module's dispose hook. Loading native extensions is unsupported.

## Examples

### Back up committed rows

```ts
import { Database } from "skathi:sqlite";

using db = new Database("notes.db", { busyTimeout: 2000 });
await db.backup("notes-copy.db", {
  pagesPerStep: 256,
  onProgress(remaining, total) {
    console.log(total - remaining, total);
  },
});
```
