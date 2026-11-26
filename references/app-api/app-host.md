# appHost

> The 0.3 way to call the embedding program's functions and receive its events. Use native modules.

Source: https://skathi.land/app-api/app-host/

- Kind: Property (Embedding)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appHost } from "skathi:app";

readonly appHost.available: boolean
readonly appHost.functions: readonly string[]
appHost.call<T = unknown>(name: string, ...args: unknown[]): Promise<T>
appHost.on(event: string, handler: (data: unknown) => void): () => void
appHost.off(event: string, handler: (data: unknown) => void): void
```

## Behavior

- `appHost.call` reaches functions registered with `Builder::function`, and `appHost.on` events sent with `Handle::emit`; both are deprecated and print a `[skathi compat]` advisory once.
- `appHost.available` is not deprecated: it still says whether the app runs inside an embedding program.
- In an app run by its own executable (`sk dev`, `sk build`), there is no embedder: `available` is `false`, `functions` is empty, `call()` rejects and `on()` never fires.

## Instead

Import the program's [native modules](../embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations.

## Related

- [import … from "native:<name>"](native-modules.md)
- [appHost.call()](host-call.md)
- [appHost.on() / off()](host-on.md)
- [appHost.available / functions](host-available.md)
