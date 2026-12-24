# appLaunch.unregisterProtocol()

> Stops links with a custom scheme from opening this app.

Source: https://skathi.land/app-api/launch-unregister-protocol/

- Kind: Method (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLaunch.unregisterProtocol(scheme: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `scheme` | `string` | The scheme, as given to `registerProtocol()`. |

Returns: `true` when links no longer open this app; `false` when they did not before, still do, or the scheme is invalid.

## Behavior

- It never removes another app's registration.
- On macOS a bundle cannot withdraw a scheme it declares, so the call makes another app that declares it the default. When no other app does, links keep opening this one and the call returns `false`; they stop when the app is deleted, or when a build without the scheme replaces it.
- On Windows, running the executable with `--sk-unregister-protocols` removes every scheme registered to the app and exits, for an uninstaller.

## Examples

### Clean up a development registration

```ts
import { appLaunch } from "skathi:app";

if (appLaunch.unregisterProtocol("notes")) console.log("notes:// no longer opens this build.");
```

## Limitations

- On Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet.

## Related

- [appLaunch.registerProtocol()](launch-register-protocol.md)
- [appLaunch.isProtocolRegistered()](launch-is-protocol-registered.md)
