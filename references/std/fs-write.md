# fs.write()

> Makes a file or replaces what is in it, optionally all at once so no reader sees half of it.

Source: https://skathi.land/std/fs-write/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.write(path: string, data: Data, options?: WriteOptions): Promise<void>

type Data = string | BufferSource | NativeBuffer | Blob

interface WriteOptions {
  atomic?: boolean     // default false
  exclusive?: boolean  // EEXIST when the file is there
  sync?: boolean       // on the disk before the promise settles
  encoding?: string    // for a string; default "utf-8"
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `path` | `string` | Absolute. The folder must be there, except the app's own folders. |
| `data` | `Data` | A string is encoded with `encoding`. A [`NativeBuffer`](native-buffer.md) is lent to the worker without a copy and is detached until the call settles; an `ArrayBuffer` or typed array is copied once. |
| `options` | `WriteOptions` | See below. |

Returns: A promise that settles once the file is written.

## Behavior

- `atomic` writes a file beside the target, syncs it, and swaps it in: a reader, or the app after a crash, sees the old content or the new one, never a mix. Use it for settings and documents. On macOS and Linux the new file keeps the old one's mode, and a link stays a link with its target replaced.
- Without `atomic` the file is cut to nothing and written in place: cheaper, but a crash in between leaves it short.
- `exclusive` rejects with `EEXIST` when the file is already there, also when another process makes it at the same moment.
- `fs.append()` adds to the end and makes the file when it is not there.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Save settings safely

```ts
import { dirs, fs, Path } from "skathi:fs";

await fs.write(Path.join(dirs.config, "settings.json"), JSON.stringify(settings, null, 2), { atomic: true });
```

## Edge cases

- `EISDIR`: the path is a folder. `ENOENT`: its folder is not there.
- `ENOSPC`: the disk is full; with `atomic` the old file is left as it was.

## Related

- [fs](fs.md)
- [dirs](fs-dirs.md)
