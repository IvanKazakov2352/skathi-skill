# appLaunch.argv / cwd / paths

> The raw command line of this process, the folder it was started in, and the arguments that name existing files or folders.

Source: https://skathi.land/app-api/launch-argv/

- Kind: Property (Launch)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appLaunch.argv: readonly string[]
readonly appLaunch.cwd: string
readonly appLaunch.paths: readonly string[]
```

## Behavior

- `argv` is the whole command line, the executable first, host flags included; the arrays are frozen.
- `paths` holds the app's own arguments (host flags left out) that exist on disk, made absolute against `cwd`. Arguments starting with `-` and URLs are skipped.
- On macOS a document does not arrive on the command line: the files the app is started with from Finder ("Open With", a double click on an associated file, a drop on the Dock icon) are added to `paths` and to `launchQueue`'s `LaunchParams.files`. Files opened that way while the app runs arrive as a `launch` event with `source: "open-file"`, and so do the starting files when macOS sends them after the app has read its launch; `launchQueue` gets them either way.
- `cwd` is the working directory at startup, absolute.
- Arguments and URLs come from whoever started the app: treat them as untrusted input.

## Examples

### Read a --profile option

```ts
import { appLaunch } from "skathi:app";

const at = appLaunch.argv.indexOf("--profile");
export const profile = (at >= 0 && appLaunch.argv[at + 1]) || "default";
```

## Edge cases

- A path is checked once at startup: it may be gone by the time the app opens it.

## Related

- [appLaunch](app-launch.md)
- [appLaunch launch event](launch-event.md)
