# appLaunch.unregisterProtocol()

> Removes this app's registration of a custom scheme.

Source: https://skathi.land/app-api/launch-unregister-protocol/

- Kind: Method (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: planned, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLaunch.unregisterProtocol(scheme: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `scheme` | `string` | The scheme, as given to `registerProtocol()`. |

Returns: `true` when a registration of this app was removed, `false` when there was none, it belongs to another app, or the scheme is invalid.

## Behavior

- It never removes another app's registration.
- Running the executable with `--sk-unregister-protocols` removes every scheme registered to the app and exits, for an uninstaller.

## Examples

### Clean up a development registration

```ts
import { appLaunch } from "skathi:app";

if (appLaunch.unregisterProtocol("notes")) console.log("notes:// no longer opens this build.");
```

## Limitations

- On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet.

## Related

- [appLaunch.registerProtocol()](launch-register-protocol.md)
- [appLaunch.isProtocolRegistered()](launch-is-protocol-registered.md)
