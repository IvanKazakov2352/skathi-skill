# dirs

> The app's own folders, which need no permission, and the user's home, documents, downloads and desktop.

Source: https://skathi.land/std/fs-dirs/

- Kind: Object (skathi:fs)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/fs.rs)

## Syntax

```ts
import { dirs } from "skathi:fs";

readonly dirs.data: string
readonly dirs.config: string
readonly dirs.cache: string
readonly dirs.logs: string
readonly dirs.temp: string
readonly dirs.home: string
readonly dirs.documents: string
readonly dirs.downloads: string
readonly dirs.desktop: string
```

## Behavior

- `data`, `config`, `cache`, `logs` and `temp` belong to the app and are named after it: on Windows under `%LOCALAPPDATA%` and `%APPDATA%`, on macOS under `~/Library`, on Linux where the XDG variables say. They are made on the first write, `0700` on macOS and Linux. `cache` holds what can be lost.
- With `SK_DATA_DIR`, or `Builder::data_dir()` in an embedded app, all five are folders under that one.
- The user's folders are where the system says they are, `""` when it has none. Reaching them needs an entry in `"permissions.fs"`: `$HOME`, `$DOCUMENTS`, `$DOWNLOADS` and `$DESKTOP` stand for them there.
- The paths are read once and do not change while the app runs. `dirs` is there even in a host without the `fs` feature.

## Related

- [fs](fs.md)
- [Path](fs-path.md)
