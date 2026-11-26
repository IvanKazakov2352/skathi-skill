# import … from "native:<name>"

> Imports a module the program that embeds Skathi built in Rust: its functions, tasks and events.

Source: https://skathi.land/app-api/native-modules/

- Kind: Interface (Embedding)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { available, on, off, search } from "native:notes";

export const available: boolean;
// The module's functions, tasks (they return a Promise) and:
export function on(event: string, handler: (data: unknown) => void): () => void;
export function off(event: string, handler: (data: unknown) => void): void;
```

## Behavior

- A Rust program declares the module as an `impl` block with `#[skathi::module]` and hands a value to `Builder::module(name, value)`: each `pub fn` taking `&self` runs on the Skathi thread and returns its value, under its camelCase name; one marked `#[task]` runs on a worker and returns a promise; `events(name = Type)` declares what `Handle::emit_to` sends.
- Arguments and results are `#[skathi::data]` types, carried as serde values. An `Err` throws, or rejects for a task, with its message; a panic becomes an `Error`.
- An event arrives in the next frame after `emit_to`. A reload drops the handlers and rejects the tasks still waiting.
- `sk types --exe <program>` and `sk dev --exe` write `src/native-modules.d.ts` with the module's real signatures.
- Not embedded, the import still works: `available` is `false`, every function throws and `on` never fires.

## Examples

### Run both embedded and standalone

```ts
import { available, search, on } from "native:notes";

export async function find(query: string): Promise<string[]> {
  if (!available) return [];
  const notes = await search(query, { limit: 20 });
  return notes.map((n) => n.title);
}

on("progress", (p) => console.log(`${p.done} of ${p.total} synced`));
```

## Related

- [appHost](app-host.md)
