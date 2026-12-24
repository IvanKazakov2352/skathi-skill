# fs

> Files and folders by path: read, write, list, copy, move and remove, inside the app's folders, picked folders and paths sk.config.json allows.

Source: https://skathi.land/std/fs/

- Kind: Object (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.pathOf(handle: FileSystemHandle): string
fs.readBytes(path: string): Promise<Uint8Array>
fs.readText(path: string, options?: { encoding?: string; fatal?: boolean }): Promise<string>
fs.write(path: string, data: Data, options?: WriteOptions): Promise<void>
fs.append(path: string, data: Data, options?: { encoding?: string; sync?: boolean }): Promise<void>
fs.list(path: string): Promise<DirEntry[]>
fs.createDir(path: string, options?: { recursive?: boolean }): Promise<void>
fs.createTemp(options?: { directory?: boolean; prefix?: string; suffix?: string }): Promise<string>
fs.stat(path: string, options?: { followLinks?: boolean }): Promise<FileInfo>
fs.exists(path: string): Promise<boolean>
fs.readLink(path: string): Promise<string>
fs.realPath(path: string): Promise<string>
fs.space(path: string): Promise<DiskSpace>
fs.rename(from: string, to: string, options?: { overwrite?: boolean }): Promise<void>
fs.copy(from: string, to: string, options?: { overwrite?: boolean; recursive?: boolean }): Promise<void>
fs.remove(path: string, options?: { recursive?: boolean; missingOk?: boolean }): Promise<void>
fs.readable(path: string, options?: ReadableOptions): ReadableStream<Uint8Array>
fs.writable(path: string, options?: WritableOptions): WritableStream<Data>
fs.file(path: string): Promise<File>
fs.open(path: string, options?: OpenOptions): Promise<FileHandle>
fs.walk(path: string, options?: WalkOptions): AsyncIterable<DirEntry>
fs.watch(path: string, options?: { recursive?: boolean }): Promise<FileWatcher>
```

## Behavior

- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.
- Call `fs.pathOf(handle)` to use a picked file or folder for this session. It returns the absolute path and grants the same access to that file or the folder and its contents, including `fs.watch()`. Choose `{ mode: "readwrite" }` to edit a folder. After a restart, call `await handle.requestPermission()` during a user gesture on the handle restored from IndexedDB, then call `fs.pathOf()` again.
- A path is checked as the file it reaches: links are followed, `..` is applied after them, so a link inside an allowed folder that points out of it is refused. On Windows and macOS the part that does not exist yet is compared without regard to case. On Windows a short name is compared as the long one; device names (`CON`, `NUL`), `file:stream`, trailing dots and the `\\?\` and `\\.\` forms are refused; and a network share is reached only through an entry on that share, so no server is contacted for a path the app may not use. The file is opened without following a last link and its real path is checked again, so a link swapped in between does not lead out.
- Whole-file calls hold the file in memory. A large file goes through [`fs.readable()`](fs-readable.md) and [`fs.writable()`](fs-writable.md), reads and writes at an offset through [`fs.open()`](fs-open.md), and a file handed to `fetch` or a decoder through [`fs.file()`](fs-file.md). [`fs.walk()`](fs-walk.md) goes through a whole tree, and [`fs.watch()`](fs-watch.md) hears what changes in one.
- Every path is absolute. Build one from [`dirs`](fs-dirs.md) with [`Path.join()`](fs-path.md); a relative path is a `TypeError`.
- `list` gives one level, `{ name, path, kind }`, with a link as `"symlink"` whatever it points at. `stat` follows links unless `followLinks` is `false`. `exists` answers `false` only when the path is not there: a path outside the permissions still rejects.
- `rename` and `copy` refuse to replace what is there unless `overwrite` is `true`. `rename` moves a link, not what it points at, and rejects with `EXDEV` across volumes. `copy` of a folder needs `recursive` and stops with `ENOTSUP` at a link inside the source or, with `overwrite`, inside the target. `remove` of a folder needs `recursive`, which never follows a link. A folder that holds one of the host's folders cannot be renamed, removed or copied whole.
- `createTemp` makes a file, or a folder with `directory`, under `dirs.temp` with a name no one else has, and answers its path. The host does not clear `dirs.temp`: remove what you make.
- A call rejects with an `Error` whose `code` says what happened: `"ENOENT"`, `"EEXIST"`, `"EACCES"`, `"ENOTDIR"`, `"EISDIR"`, `"ENOTEMPTY"`, `"EXDEV"`, `"ENOSPC"`, `"EBUSY"`, `"ENOTSUP"` and the rest, the same names on every platform. `osError` is the system's own number and `path` the path. A path outside the folders above is `"EFORBIDDEN"`, a `NotAllowedError` whose message names the entry to add.
- Disk work runs on one of four worker threads and settles the next time the window or worker that made it takes its results (in a window, on the next frame); the JS thread never waits on the disk. Only the path check that needs no disk runs before the call returns.
- `sk check` compares a literal absolute path with the literal entries of `"permissions.fs"` (SK6008), warns about an entry that opens a whole home folder or disk (SK6009), and warns about a package in node_modules that imports `skathi:fs` (SK6005).

## Examples

### Watch a folder from a button click

```ts
import { fs } from "skathi:fs";

async function watchProject() {
  const folder = await showDirectoryPicker();
  const watcher = await fs.watch(fs.pathOf(folder), { recursive: true });
  watcher.onchange = (event) => console.log(event.changes);
  return watcher;
}
```

### Keep a list of recent files

```ts
import { dirs, fs, Path } from "skathi:fs";

const file = Path.join(dirs.data, "recent.json");
const recent: string[] = (await fs.exists(file)) ? JSON.parse(await fs.readText(file)) : [];
recent.unshift(opened);
await fs.write(file, JSON.stringify(recent.slice(0, 20)), { atomic: true });
```

### Read a folder the user keeps reports in

sk.config.json: "permissions": { "fs": { "read": ["$DOCUMENTS/Reports"] } }

```ts
import { dirs, fs, Path } from "skathi:fs";

const folder = Path.join(dirs.documents, "Reports");
const csv = (await fs.list(folder)).filter((e) => e.kind === "file" && Path.extname(e.name) === ".csv");
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: the path is outside the app's folders and `"permissions.fs"`, a link leads out of them, it is one of the host's folders, or a write was asked of a `"read"` entry.
- `NotSupportedError`: the host was built without the `fs` feature. Hosts that `sk build` uses have it.
- `TypeError`: a path that is not a string, is relative, or has a NUL character or a lone surrogate; on Windows also a device path or a name Windows does not take as a file name.
- `RangeError`: a file over 1 GiB given to `readBytes` or `readText` (stream it with `fs.readable()`), or an encoding `skathi:encoding` does not know.

## Types

### AppendOptions

```ts
export interface AppendOptions {
    encoding?: string;
    sync?: boolean;
}
```

### Data

What `write`, `append`, `writable` and `FileHandle.write` take. A `NativeBuffer` is detached until the call settles.

```ts
export type Data = string | BufferSource | NativeBuffer | Blob;
```

### DirEntry

```ts
export interface DirEntry {
    readonly name: string;
    readonly path: string;
    /** A link is `"symlink"`, whatever it points at. */
    readonly kind: EntryKind;
}
```

### DiskSpace

```ts
export interface DiskSpace {
    readonly total: number;
    readonly free: number;
    /** What this user may still write. */
    readonly available: number;
}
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

### ReadTextOptions

```ts
export interface ReadTextOptions {
    /** Default `"utf-8"`; a byte order mark of the encoding is dropped. */
    encoding?: string;
    /** Rejects on bytes that do not decode instead of putting U+FFFD in their place. */
    fatal?: boolean;
}
```

### WatchOptions

```ts
export interface WatchOptions {
    /** Folders under it too. On Linux each folder takes one of the system's inotify watches. */
    recursive?: boolean;
}
```

## Related

- [fs.write()](fs-write.md)
- [fs.readable()](fs-readable.md)
- [fs.open()](fs-open.md)
- [fs.walk()](fs-walk.md)
- [fs.watch()](fs-watch.md)
- [dirs](fs-dirs.md)
- [Path](fs-path.md)
