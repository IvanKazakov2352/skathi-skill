# skathi:sqlite

> Keep local data in a SQLite file or a private memory database. Query rows, group writes in transactions and make encrypted copies.

Source: https://skathi.land/std/sqlite/

- Kind: Namespace (skathi:sqlite)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. [Workers](../guides/workers.md)

## Syntax

```ts
import { Database, Statement, SQLiteError, SQL } from "skathi:sqlite";
```

## Behavior

- Use [Database](sqlite-database.md) to open a file, then pass values separately to a [Statement](sqlite-statement.md). SQLite includes JSON, date and time functions, math functions and FTS5.
- For long queries, use [SQL](sqlite-sql.md) to run on a SQLite thread. For synchronous queries with expensive JavaScript callbacks, use a [worker](../guides/workers.md). Open the file separately in each context. Connections cannot be sent with `postMessage`.
- A new file uses write-ahead logging (WAL). Readers can continue while one writer holds a transaction. Set `busyTimeout` in milliseconds to let a second writer wait. An existing file keeps its journal mode.
- The desktop and IoT hosts include SQLite. An embedder enables the `sqlite` feature of the `skathi` crate. In a host built without it, importing works and construction throws `NotSupportedError`.

## Examples

### Save and find notes

```ts
import { Database } from "skathi:sqlite";

using db = new Database("notes.db");
db.run("CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, title TEXT)");
db.run("INSERT INTO notes(title) VALUES (?)", "Read later");
const rows = db.query("SELECT id, title FROM notes WHERE title LIKE ?").all("Read%");
```
