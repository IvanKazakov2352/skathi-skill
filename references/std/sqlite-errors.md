# SQLiteError

> Inspect the primary and extended SQLite result codes and the byte offset of a SQL error.

Source: https://skathi.land/std/sqlite-errors/

- Kind: Class (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/sqlite/error.rs)

## Syntax

```ts
import { SQLiteError } from "skathi:sqlite";

export interface SQLiteError extends Error {
    readonly name: "SQLiteError";
    /** The extended code's name: `"SQLITE_CONSTRAINT_UNIQUE"`. */
    readonly code: string;
    /** The extended code: 2067. */
    readonly errno: number;
    /** The primary code's name: `"SQLITE_CONSTRAINT"`. */
    readonly baseCode: string;
    /** Where in the SQL, from `sqlite3_error_offset`; -1 when SQLite does not say. */
    readonly byteOffset: number;
}
new SQLiteError(): SQLiteError
```

## Behavior

- Check `code` for an extended name such as `SQLITE_CONSTRAINT_UNIQUE`, `errno` for its number, and `baseCode` for the whole family. `byteOffset` is a UTF-8 byte position or −1.
- Opening a forbidden file throws NotAllowedError with code EFORBIDDEN. A refusal inside SQL has code SQLITE_PERM. SQLITE_BUSY can mean a conflicting file lock or a connection held by a transaction or cursor.

## Examples

### Distinguish a unique constraint

```ts
import { Database, SQLiteError } from "skathi:sqlite";

using db = new Database();
db.run("CREATE TABLE tags(name TEXT UNIQUE)");
try {
  db.run("INSERT INTO tags VALUES ('one'), ('one')");
} catch (error) {
  if (!(error instanceof SQLiteError) || error.code !== "SQLITE_CONSTRAINT_UNIQUE") throw error;
}
```
