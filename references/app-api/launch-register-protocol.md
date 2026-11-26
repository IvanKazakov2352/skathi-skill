# appLaunch.registerProtocol()

> Makes links with a custom scheme (`notes://…`) start this app, for the current user.

Source: https://skathi.land/app-api/launch-register-protocol/

- Kind: Method (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: planned, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLaunch.registerProtocol(scheme: string): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `scheme` | `string` | A letter, then up to 62 letters, digits, `+`, `-` or `.`. Case, a trailing `:` and `//` are ignored. |

Returns: `undefined`.

## Behavior

- It writes the scheme under `HKEY_CURRENT_USER\Software\Classes`: no administrator rights. A link then starts the app with the URL, which arrives as `appLaunch.url`, or as a `launch` event when the app is already running with `singleInstance`.
- A packaged app registers the schemes listed in `"protocols"` in `sk.config.json` by itself at every start; call this only for a scheme the user turns on at run time.
- In a development host it points the scheme at the development build and prints an advisory; unregister it when done.

## Examples

### An opt-in link handler

```ts
import { appLaunch } from "skathi:app";

export function setLinkHandler(on: boolean): boolean {
  if (on) appLaunch.registerProtocol("notes");
  else appLaunch.unregisterProtocol("notes");
  return appLaunch.isProtocolRegistered("notes");
}
```

## Edge cases

- It throws a `TypeError` for an invalid scheme; for a reserved one (`http`, `https`, `file`, `ftp`, `mailto`, `tel`, `data`, `blob`, `javascript`, `about`, `vbscript`, `search-ms`, any `ms-*`); for a scheme registered to another app, which Skathi never takes over; and in an MSIX-packaged app, which declares its protocols in its manifest instead.
- Without `"singleInstance": true`, every link starts a new process.

## Limitations

- On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet.

## Related

- [appLaunch.unregisterProtocol()](launch-unregister-protocol.md)
- [appLaunch.isProtocolRegistered()](launch-is-protocol-registered.md)
- [appLaunch.url](launch-url.md)
