# appDevtools.enable() / disable()

> Starts or stops the devtools listener at run time; `isEnabled()` reads the current state.

Source: https://skathi.land/app-api/devtools-enable/

- Kind: Method (Devtools)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appDevtools.enable(): boolean
appDevtools.disable(): boolean
appDevtools.isEnabled(): boolean
```

Returns: The state afterwards: `true` when the devtools are on.

## Behavior

- `enable()` binds a fresh port and token and publishes them for the inspector. Calling it while on changes nothing, so an attached inspector keeps its connection.
- `disable()` closes the listener and the inspector connections and deletes the handshake file.
- A refused change prints an advisory and returns the unchanged state: `disable()` while `SK_DEVTOOLS=1` holds them on.

## Examples

### Turn the devtools off in production settings

In the entry module, before the user can press F12.

```ts
import { appDevtools } from "skathi:app";

if (localStorage.getItem("developerMode") !== "1") appDevtools.disable();
```

## Limitations

- In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check.

## Related

- [appDevtools.onChange()](devtools-on-change.md)
- [appDevtools.info()](devtools-info.md)
- [appDevtools](app-devtools.md)
