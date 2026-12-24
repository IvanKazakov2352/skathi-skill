# fs.walk()

> Every entry under a folder, depth first, without following links, optionally filtered by a glob.

Source: https://skathi.land/std/fs-walk/

- Kind: Function (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { fs } from "skathi:fs";

fs.walk(path: string, options?: WalkOptions): AsyncIterable<DirEntry>

interface WalkOptions {
  glob?: string | string[]  // matched against the path from the folder, with "/"
  depth?: number            // levels to go down; 1 is the folder's own entries
}
```

## Behavior

- Entries come in batches of 256 read on a worker, each folder by name, a folder before what it holds. The folder itself is not an entry.
- A link is an entry with `kind: "symlink"` and is never entered, whatever it points at; on Windows a junction is a link too. Decide yourself whether to follow one.
- `glob` keeps the entries whose path from the folder matches, written with `/` on every platform and the syntax of [`Glob`](glob.md), case-sensitive on every platform: `*.jpg` does not match `PHOTO.JPG`. A pattern starting with `!` drops what it matches. The whole tree is still walked, a folder dropped with `!dir/**` too: limit it with `depth`.
- A folder inside one of the host's own folders or outside what the app may read, one the system will not open (`EACCES`, `EPERM`), one that went away, and one swapped for a link after it was listed are listed but not entered. A name that is not text is left out.
- Leaving a `for await` early stops the walk.
- The app's own folders, [`dirs.data`, `dirs.config`, `dirs.cache`, `dirs.logs` and `dirs.temp`](fs-dirs.md), need no permission; the first write makes them. For paths outside those folders, use `fs.pathOf()` or add an entry to [`"permissions.fs"`](../sk-config.md#permissions) in sk.config.json: `"read"` for reading, `"write"` for both. An entry is an absolute path or starts with `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` or `$DESKTOP`; an object `{ "windows": …, "macos": …, "linux": … }` gives one per platform. The folders the host writes itself (storage, the HTTP and bytecode caches, the WebView profile) are refused even when an entry covers them. An app embedded in another program reaches what that program allows with `Builder::allow_fs_read()` and `Builder::allow_fs_write()`, and the `fs` feature of the `skathi` crate must be on.

## Examples

### Find the images in a folder tree

```ts
import { fs } from "skathi:fs";

const images: string[] = [];
for await (const entry of fs.walk(folder, { glob: ["**/*.{png,jpg,jpeg,PNG,JPG,JPEG}", "!**/thumbnails/**"] })) {
  if (entry.kind === "file") images.push(entry.path);
}
```

## Edge cases

- `ENOENT`, `ENOTDIR` or `EFORBIDDEN` for the folder itself reject the first step; any other failure to read a folder in the tree rejects the step after the entries gathered before it.
- `RangeError`: a glob that does not parse.

## Related

- [fs](fs.md)
- [fs.readable()](fs-readable.md)
- [fs.watch()](fs-watch.md)
