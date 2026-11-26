# appHost.available / functions

> Whether the app runs inside an embedding program, and the names of the functions it registered.

Source: https://skathi.land/app-api/host-available/

- Kind: Property (Embedding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appHost.available: boolean
readonly appHost.functions: readonly string[]
```

## Behavior

- Each native module has an `available` export of its own, which is the check to use before calling it.
- `functions` lists only names registered with the deprecated `Builder::function`, sorted and frozen.

## Examples

### Show embedder-only settings

```ts
import { appHost } from "skathi:app";

export const embedded = appHost.available;
```

## Related

- [import … from "native:<name>"](native-modules.md)
- [appHost](app-host.md)
