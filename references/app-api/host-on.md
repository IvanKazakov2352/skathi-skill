# appHost.on() / off()

> Listens for an event sent with `Handle::emit`. Deprecated: use a native module's `on`.

Source: https://skathi.land/app-api/host-on/

- Kind: Method (Embedding)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appHost.on(event: string, handler: (data: unknown) => void): () => void
appHost.off(event: string, handler: (data: unknown) => void): void
```

Returns: `on()` returns a function that removes the handler, like `off()`.

## Behavior

- An event arrives in the app's next frame after `Handle::emit`. One sent while nothing listens is dropped, not queued.

## Edge cases

- Not embedded: handlers are kept and never called.

## Instead

Import the program's [native modules](../embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations.

## Related

- [import … from "native:<name>"](native-modules.md)
- [appHost.call()](host-call.md)
- [appHost](app-host.md)
