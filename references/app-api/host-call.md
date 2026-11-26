# appHost.call()

> Calls a function the embedding program registered with `Builder::function`, with JSON arguments. Deprecated: use a native module.

Source: https://skathi.land/app-api/host-call/

- Kind: Method (Embedding)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appHost.call<T = unknown>(name: string, ...args: unknown[]): Promise<T>

interface AppHostError extends Error {
  readonly function: string;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | The name given to `Builder::function`. |
| `...args` | `unknown[]` | Passed to the handler as one JSON array. |

Returns: A promise for the parsed result. `T` is only a type assertion; nothing checks the shape.

## Behavior

- When the handler rejects, panics, or drops its reply, the promise rejects with an `AppHostError`: `name` is `"AppHostError"`, `message` is the embedder's text, and `function` the name called.

## Edge cases

- A name the embedder did not register rejects with a `TypeError` that lists the names it has.
- Not embedded: it rejects with an `AppHostError` and prints an advisory once.
- A reload rejects the waiting calls with "the page unloaded before the host answered".

## Instead

Import the program's [native modules](../embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations.

## Related

- [import … from "native:<name>"](native-modules.md)
- [appHost.on() / off()](host-on.md)
- [appHost](app-host.md)
