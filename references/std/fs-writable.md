# fs.writable()

> A stream that writes its chunks to a file in order, done on close and taken back on abort.

Source: https://skathi.land/std/fs-writable/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.writable(path: string, options?: WritableOptions): WritableStream<Data>

interface WritableOptions {
  append?: boolean     // add to the end
  atomic?: boolean     // the file appears on close()
  exclusive?: boolean  // EEXIST when the file is there
}
```

Returns: The stream, at once. The file is opened on a worker at the first write, or at `close()` when nothing was written; `abort()` before either leaves the path as it was.

## Behavior

- A chunk is anything [`fs.write()`](fs-write.md) takes: a string as UTF-8, a typed array, an `ArrayBuffer`, a `NativeBuffer` (lent until its write settles) or a `Blob`.
- A write answers once its chunk is taken, while less than 8 MiB waits for the disk; past that it answers when the disk catches up. So a resolved `write()` means the chunk was accepted, not written: `close()` resolving is when everything is. A write that fails rejects the next write, or `close()`, and nothing queued after it is written. A `NativeBuffer` chunk always waits for its own write, since it is lent.
- Without options the file is made, or emptied at the first chunk, and written in place. `append` adds to the end. `atomic` writes beside the file and swaps it in on `close()`: until then readers see the old one.
- `abort()` takes back what it can: with `atomic` the old file stays as it was, and a file the stream made is removed. What `append` added stays, as something else may have appended after it. A file the stream emptied stays empty, after `abort()` or a failed `close()` alike.
- On macOS and Linux a device takes its chunks on a thread of its own, and `abort()` ends a write that waits for it within about 100 ms.
- A refused path, a missing folder or `exclusive` with the file there is the error of the first write. A bad argument (a relative path, `append` with `atomic` or `exclusive`) throws at once.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Write a report row by row

```ts
import { dirs, fs, Path } from "skathi:fs";

const writer = fs.writable(Path.join(dirs.documents, "report.csv"), { atomic: true }).getWriter();
for (const row of rows) await writer.write(row.join(",") + "\n");
await writer.close();
```

## Edge cases

- `EINVAL`: the file is the one an `fs.readable()` stream is reading, or the chunk is an `fs.file()` of it, which a plain write would empty. Write with `atomic`.
- `ENOSPC`: the disk is full; with `atomic` the old file is left as it was.

## Related

- [fs.readable()](fs-readable.md)
- [fs.write()](fs-write.md)
- [fs](fs.md)
