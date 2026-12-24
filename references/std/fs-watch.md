# fs.watch()

> Changes to a folder, a folder tree or one file, in batches, as events or through `for await`.

Source: https://skathi.land/std/fs-watch/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.watch(path: string, options?: { recursive?: boolean }): Promise<FileWatcher>

interface FileWatcher extends EventTarget, AsyncIterable<FileChange[]> {
  onchange: ((event: Event & { changes: FileChange[] }) => void) | null
  onerror: ((event: Event & { error: FileSystemError; message: string }) => void) | null
  close(): void
  [Symbol.dispose](): void
}

interface FileChange {
  kind: "created" | "modified" | "removed" | "renamed" | "rescan"
  path: string
  from?: string  // the old path of a "renamed"
}
```

## Behavior

- The promise resolves once the system watch is set: a change made after that is reported, or covered by a `rescan`. Changes come in batches gathered over 50 ms: repeats of one path become one change, a file made and removed within the batch is left out, and one removed and made again is `modified`. Batches wait for the first listener or `next()`, so setting `onchange` right after the `await` misses none.
- `"rescan"` names a path whose changes were not all kept, as when a burst outruns the system or this module: read that path again. It is a folder, the watched folder, or the watched file of a single-file watch. It is never left out silently. A path that JS strings cannot hold exactly (a name that is not valid UTF-8 or UTF-16) is not reported; its folder comes as a `rescan` instead.
- Every path is checked as the calls above check it. Each batch is checked with the permissions of that moment. A change outside what the app may read, or inside one of the host's own folders, is never delivered, and the `from` of a rename from such a place is left out. When the watched path itself is no longer allowed, an `EFORBIDDEN` error ends the watcher. Paths start with the path given to `watch`, with the platform's separators: on Windows `C:/data/notes` is reported as `C:\data\notes`.
- `recursive` watches the folders under it too, and does not follow links into others. A folder that appears in it, made or moved in, is listed once it is reported, and what it holds comes as `created`, since no system reports what a folder moved in holds and Linux misses what is put in a new folder at once. Past 4096 entries looked at in one batch, the watched folder comes as a `rescan` instead, and a folder that cannot be listed whole comes as a `rescan` of that folder. While a folder fills, a file may come as `created` twice.
- A file is watched through its folder, by name, so it outlives an atomic save such as `fs.write(path, data, { atomic: true })`, whose temporary file never shows. Removing the file does not close the watcher; it reports `removed`, then `created` or `modified` when the file comes back. The file is reported by the path given, also when that path is a link; a save that replaces the link itself is not seen, since the folder watched is the one the link leads to. Removing, renaming or moving the watched folder, or the folder of a watched file, reports `removed` for the path given and closes the watcher, and nothing from the folder's new place is delivered. Windows does not report a rename of the watched folder itself: the watcher learns of it at the next change in it.
- At most 64 watchers are open at once; the next `fs.watch()` rejects with `EMFILE`. `close()`, `using` and leaving a `for await` free the watcher's place at once and stop its changes; the system watch goes a moment later. A watcher with no listener and no pending `next()` is closed when it is collected, and a reload of the page closes them all.
- On Windows a watch holds its folder open: the folder itself can still be renamed or removed, but a folder above it cannot be renamed or moved until the watcher is closed.
- On Linux each folder of a recursive watch takes one of the user's inotify watches. Running out rejects with `ENOSPC`, whose message names the setting to raise: `fs.inotify.max_user_watches`. `/proc`, `/sys` and other virtual file systems report no changes.
- On macOS a rename comes as `"removed"` of the old path and `"created"` of the new one, and a change soon after a file is made may come as `"created"` again. The system sends a path's earlier changes again with a new one, so there a batch ends each path as the disk has it: `"removed"` when it is gone, which may also name a file made and removed within the batch.
- On a network share, changes made by other machines arrive only where the server reports them; a share that does not is quiet.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Reload settings when they change on disk

```ts
import { dirs, fs, Path } from "skathi:fs";

const file = Path.join(dirs.config, "settings.json");
const watcher = await fs.watch(file);
watcher.onchange = async (event) => {
  if (event.changes.some((c) => c.kind !== "removed")) apply(JSON.parse(await fs.readText(file)));
};
```

### Follow a project folder until the view closes

In a component's setup; the loop runs on its own, and closing the watcher ends it however quiet the folder is.

```ts
import { fs, type FileWatcher } from "skathi:fs";
import { onUnmounted, ref } from "vue";

const failure = ref<Error | null>(null);
let watcher: FileWatcher | undefined;
let unmounted = false;
onUnmounted(() => {
  unmounted = true;
  watcher?.close();
});

async function follow() {
  watcher = await fs.watch(folder, { recursive: true });
  if (unmounted) return watcher.close();
  for await (const changes of watcher) {
    for (const change of changes) {
      if (change.kind === "rescan") await reloadTree(change.path);
      else updateEntry(change);
    }
  }
}
follow().catch((e: Error) => (failure.value = e));
```

## Edge cases

- `ENOENT`: the path is not there. `EFORBIDDEN`: it is outside what the app may read.
- `EMFILE`: 64 watchers are open; close one, or use `using`.
- `ENOSPC` on Linux: the system ran out of inotify watches.
- A failure after the watch is set comes as an `error` event; when the system stopped watching, the watcher is closed after it. For an iterator it rejects the pending `next()` and closes the watcher, since `for await` does not call `return()` after an error.

## Types

### FileChangeEvent

```ts
export interface FileChangeEvent extends Event {
    readonly changes: FileChange[];
}
```

### FileChangeKind

`rescan`: changes under `path` were not all kept; read it again.

```ts
export type FileChangeKind = "created" | "modified" | "removed" | "renamed" | "rescan";
```

### FileWatchErrorEvent

```ts
export interface FileWatchErrorEvent extends Event {
    readonly error: FileSystemError;
    readonly message: string;
}
```

## Related

- [fs](fs.md)
- [fs.walk()](fs-walk.md)
