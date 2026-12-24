# fs.file()

> A web `File` over a file on disk that reads the disk only when it is read.

Source: https://skathi.land/std/fs-file/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.file(path: string): Promise<File>
```

Returns: A promise of a `File` named after the path's last part, with its type from the extension.

## Behavior

- The size and modification time are taken on a worker; no byte is read until the `File` is. It goes wherever a `Blob` does: `fetch` and `FormData` bodies, `Response`, `createImageBitmap`, `ImageDecoder`, `slice()` and `stream()`.
- If the file changes after the `File` was made, reading it fails with `NotReadableError`, as a picked file does in a browser.
- A file that reports no size but has content, as `/proc` and `/sys` files on Linux do, is read whole when the `File` is made, since its size could not be known otherwise.
- Reading the `File` later needs nothing more: the path was checked once, here.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Upload a file without reading it first

```ts
import { fs } from "skathi:fs";

const body = new FormData();
body.append("file", await fs.file(path));
await fetch(uploadUrl, { method: "POST", body });
```

## Edge cases

- `ENOTSUP`: a device, which a `File` cannot stand for. Read it with `fs.open()`.

## Related

- [fs.readable()](fs-readable.md)
- [fs](fs.md)
