# app.getVersion()

> Returns the app's own version string.

Source: https://skathi.land/std/app-get-version/

- Kind: Function (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/app.rs)

## Syntax

```ts
import { app } from "skathi:app";

app.getVersion(): string
```

Returns: `"version"` from `sk.config.json`, else the one in `package.json`, else `"0.0.0"`.

## Behavior

- It is the string `sk build` stamps into the executable's version resource and the macOS bundle.
- In an embedded app it is the version in the embedder's payload.
- The version of Skathi itself is [`runtime.version`](runtime.md).

## Examples

### Send the version with a bug report

```ts
import { app } from "skathi:app";

export async function sendReport(text: string): Promise<void> {
  await fetch("https://example.com/reports", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ text, version: app.getVersion() }),
  });
}
```

## Related

- [app](app.md)
- [runtime](runtime.md)
