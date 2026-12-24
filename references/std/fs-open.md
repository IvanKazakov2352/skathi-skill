# fs.open()

> A file kept open for reads and writes at a position of its own or at an offset, devices and pipes included.

Source: https://skathi.land/std/fs-open/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.open(path: string, options?: OpenOptions): Promise<FileHandle>

interface OpenOptions {
  read?: boolean       // default true
  write?: boolean
  create?: boolean     // make it when it is not there
  truncate?: boolean   // empty it
  append?: boolean     // every write at the end
  exclusive?: boolean  // EEXIST when it is there
}

interface FileHandle {
  read(length: number, options?: { at?: number }): Promise<Uint8Array>
  write(data: Data, options?: { at?: number }): Promise<number>
  truncate(size: number): Promise<void>
  sync(): Promise<void>
  stat(): Promise<FileInfo>
  close(): Promise<void>
  [Symbol.asyncDispose](): Promise<void>
}
```

## Behavior

- Without `at` a handle reads and writes at its own position, which moves on; with `at` it reads or writes there and the position stays. `at` with `append` is a `TypeError`: systems disagree on what it would do.
- `read` may answer fewer bytes than asked before the end, as a device or a pipe does. Only an empty array is the end.
- The calls of one handle run one at a time, in the order made, so a write followed by a read need not wait for the write in between. `close()` settles after the calls before it; calls after it reject.
- On macOS and Linux a handle takes a device such as `/dev/ttyUSB0` or a named pipe, which the whole-file calls refuse. Opening one never blocks, and such a handle runs its calls on a thread of its own, so it holds up no other handle or stream. Within the handle a read waits until data comes, and the calls after it wait with it; `close()` ends that wait within about 100 ms, and the read rejects with `EIO`.
- Connect the writer of a named pipe before reading from it: with none, a read may answer the end at once rather than wait.
- On Windows no path reaches a device or a pipe, so a handle never waits for data; a read from a slow network share runs to its end, and `close()` does not cut it short.
- At most 256 handles are open at once; the next `fs.open()` rejects with `EMFILE`. One that is collected unclosed is closed then, but close handles yourself: `await using` does it at the end of the block.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Patch a header in place

```ts
import { fs } from "skathi:fs";

await using file = await fs.open(path, { write: true });
const header = await file.read(16, { at: 0 });
header[4] = version;
await file.write(header, { at: 0 });
```

### Talk to a serial device on Linux

sk.config.json: "permissions": { "fs": { "write": [{ "linux": "/dev/ttyUSB0" }] } }. The port keeps the settings it already has, and the read waits until the device answers, so a timer closes the port if it does not, and the read rejects with `EIO`. A second `close()` does nothing. For a serial port, [`serial.open()`](serial-open.md) is the better way: it sets the speed and framing, reads with a timeout, keeps the port to this app and works on Windows too.

```ts
import { fs } from "skathi:fs";

const port = await fs.open("/dev/ttyUSB0", { write: true });
const timeout = setTimeout(() => port.close(), 2000);
try {
  await port.write("STATUS\n");
  const reply = new TextDecoder().decode(await port.read(256));
  console.log(reply);
} finally {
  clearTimeout(timeout);
  await port.close();
}
```

## Edge cases

- `ENOENT`: the file is not there and neither `create` nor `exclusive` was given.
- `EACCES`: `write` on a handle opened without it, or `read` on one opened with `read: false`.
- `ENOTSUP`: a socket, or a pipe opened for writing that nothing reads yet.
- `TypeError`: `create`, `truncate` or `exclusive` without `write` or `append`, `truncate` with `append`, or `truncate()` on a handle opened with `append`.
- `RangeError`: `read(0)`. `sync()` on a handle that only reads does nothing.

## Types

### Data

What `write`, `append`, `writable` and `FileHandle.write` take. A `NativeBuffer` is detached until the call settles.

```ts
export type Data = string | BufferSource | NativeBuffer | Blob;
```

### FileInfo

```ts
export interface FileInfo {
    readonly kind: EntryKind;
    readonly size: number;
    readonly modified: Date;
    /** `null` where the file system does not keep it. */
    readonly created: Date | null;
    readonly accessed: Date | null;
    readonly readonly: boolean;
}
```

## Related

- [fs.readable()](fs-readable.md)
- [fs](fs.md)
