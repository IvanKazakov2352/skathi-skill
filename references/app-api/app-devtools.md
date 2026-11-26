# appDevtools

> Turns the devtools off or back on at run time, opens the inspector from code, and reports their state.

Source: https://skathi.land/app-api/app-devtools/

- Kind: Property (Devtools)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appDevtools } from "skathi:app";

readonly appDevtools.available: boolean
appDevtools.isEnabled(): boolean
appDevtools.enable(): boolean
appDevtools.disable(): boolean
appDevtools.open(): boolean
appDevtools.info(): DevtoolsInfo
appDevtools.onChange(listener: (enabled: boolean) => void): () => void
```

## Behavior

- With devtools on, the app listens on a local port for the inspector and F12 opens it. See [Devtools](../devtools/overview.md).
- `"devtools": false` in `sk.config.json` starts the app with them off; the environment variable `SK_DEVTOOLS=1` turns them on and makes `disable()` refuse.

## Examples

### A Developer menu

```ts
import { appDevtools } from "skathi:app";

export const developerMenu = () =>
  appDevtools.available
    ? [
        { label: "Open inspector", onSelect: () => appDevtools.open() },
        { label: appDevtools.isEnabled() ? "Turn devtools off" : "Turn devtools on", onSelect: () => (appDevtools.isEnabled() ? appDevtools.disable() : appDevtools.enable()) },
      ]
    : [];
```

## Limitations

- In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check.

## Related

- [appDevtools.enable() / disable()](devtools-enable.md)
- [appDevtools.open()](devtools-open.md)
- [appDevtools.info()](devtools-info.md)
- [appDevtools.onChange()](devtools-on-change.md)
