# fs.readable()

> A file as a stream of chunks, read ahead on a worker, for files too large to hold or to pipe somewhere.

Source: https://skathi.land/std/fs-readable/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.readable(path: string, options?: ReadableOptions): ReadableStream<Uint8Array>

interface ReadableOptions {
  start?: number      // the first byte; default 0
  end?: number        // the byte after the last one, as Blob.slice() counts
  chunkSize?: number  // up to 1 MiB; default 64 KiB
}
```

Returns: The stream, at once. The file is opened on a worker at the first read.

## Behavior

- Each chunk is a `Uint8Array` over the bytes the worker read, without a copy. A worker reads ahead of what the app has taken, up to 4 MiB (at least 2 chunks, at most 64), one chunk a job so other streams get their turn, and no further, so a file of any size takes the same memory.
- On macOS and Linux a device such as `/dev/ttyUSB0` is read on a thread of its own and only 2 chunks ahead, as what is read from it cannot be read again; a chunk is what one read gave, so it may be short. Cancelling the stream ends a read that waits for data within about 100 ms. Each such stream counts against the 256 open handles of [`fs.open()`](fs-open.md). On Windows no path reaches a device.
- A refused path, a missing file or a folder is the error of the first read. An argument that cannot work (a relative path, `chunkSize` 0 or over 1 MiB, `end` before `start`) throws at once.
- Chunks reach JS once a frame. A larger `chunkSize` moves more per frame: use 1 MiB to copy a large file, the default to parse as it comes.
- `pipeTo(fs.writable(other))` copies a file in pieces. Writing back to the file being read is refused with `EINVAL` rather than emptying it, as is a chunk that is an [`fs.file()`](fs-file.md) of the file written; write with `{ atomic: true }` for that. `(await fs.file(p)).stream().pipeTo(fs.writable(p))` is not caught, as that stream is not this module's: it empties the file before reading it.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Count the lines of a large log

```ts
import { dirs, fs, Path } from "skathi:fs";

let lines = 0;
for await (const chunk of fs.readable(Path.join(dirs.logs, "app.log"), { chunkSize: 1 << 20 })) {
  for (const byte of chunk) if (byte === 10) lines++;
}
```

### Save a download to disk

```ts
import { dirs, fs, Path } from "skathi:fs";

const response = await fetch(url);
await response.body!.pipeTo(fs.writable(Path.join(dirs.cache, "model.bin"), { atomic: true }));
```

## Edge cases

- `ENOENT`: the file is not there. `EISDIR`: it is a folder.
- `ENOTSUP`: a pipe or a socket. Open one with `fs.open()`.

## Related

- [fs.writable()](fs-writable.md)
- [fs.file()](fs-file.md)
- [fs.open()](fs-open.md)
- [fs](fs.md)
