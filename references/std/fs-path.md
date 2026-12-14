# Path

> Path strings by the rules of the platform the app runs on, without the disk.

Source: https://skathi.land/std/fs-path/

- Kind: Object (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { Path } from "skathi:fs";

readonly Path.sep: "\\" | "/"
Path.join(...parts: string[]): string
Path.normalize(path: string): string
Path.dirname(path: string): string
Path.basename(path: string, suffix?: string): string
Path.extname(path: string): string
Path.isAbsolute(path: string): boolean
Path.relative(from: string, to: string): string
```

## Behavior

- On Windows both `/` and `\` separate and the result uses `\`; a path is absolute from a drive (`C:\`) or a share (`\\server\share`). Elsewhere only `/`.
- `normalize` and `join` resolve `.` and `..` as text; [`fs.realPath()`](fs.md) resolves links on the disk.
- `relative` answers `to` itself when the two are on different drives or shares.

## Examples

### A file beside another

```ts
import { Path } from "skathi:fs";

const backup = Path.join(Path.dirname(file), `${Path.basename(file, ".json")}.bak.json`);
```

## Related

- [fs](fs.md)
- [dirs](fs-dirs.md)
