# appLaunch.registerProtocol()

> Makes links with a custom scheme (`notes://…`) start this app, for the current user.

Source: https://skathi.land/app-api/launch-register-protocol/

- Kind: Method (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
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

- A link then starts the app with the URL, which arrives as `appLaunch.url`, or as a `launch` event when the app is already running (on Windows, with `singleInstance`).
- On Windows it writes the scheme under `HKEY_CURRENT_USER\Software\Classes`: no administrator rights.
- On Windows a packaged app registers the schemes listed in `"protocols"` in `sk.config.json` by itself at every start; call this only for a scheme the user turns on at run time.
- On macOS the bundle must declare the scheme: list it in `"protocols"`, which `sk build` and `sk dev` write to `CFBundleURLTypes`, or in the Info.plist of a bundle of your own. macOS then knows the app as one that can open the links, and this call makes it the user's default among the apps that declare the scheme, taking it over from another one.
- On macOS the change is in effect when the call returns. If macOS asks the user first, the call does not wait for the answer: an advisory says that links do not open the app yet, and `isProtocolRegistered()` tells when they do.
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

- It throws a `TypeError` for an invalid scheme; for a reserved one (`http`, `https`, `file`, `ftp`, `mailto`, `tel`, `data`, `blob`, `javascript`, `about`, `vbscript`, `search-ms`, any `ms-*`); on Windows, for a scheme registered to another app, which Skathi never takes over; and in an MSIX-packaged app, which declares its protocols in its manifest instead.
- On macOS it also throws a `TypeError` when the app does not run from a bundle, when the bundle does not declare the scheme, and when the app is in a temporary folder, where macOS does not offer it for links.
- With several copies of one app on a Mac, macOS chooses the copy that opens the links.
- On Windows, without `"singleInstance": true`, every link starts a new process.

## Limitations

- On Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet.

## Related

- [appLaunch.unregisterProtocol()](launch-unregister-protocol.md)
- [appLaunch.isProtocolRegistered()](launch-is-protocol-registered.md)
- [appLaunch.url](launch-url.md)
