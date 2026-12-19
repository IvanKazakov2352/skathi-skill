# appDevtools.info()

> Describes the devtools of this process: on or off, held on, the port, the F12 gate and whether it has opened an inspector.

Source: https://skathi.land/app-api/devtools-info/

- Kind: Method (Devtools)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appDevtools.info(): DevtoolsInfo

interface DevtoolsInfo {
  enabled: boolean;
  locked: boolean; // SK_DEVTOOLS=1 holds them on
  port: number | null;
  pid: number;
  key: boolean; // F12 opens the inspector
  inspectors: number; // 0 or 1
  slot: string; // the build folder whose devtools.json this process publishes
}
```

Returns: A fresh object on each call.

## Behavior

- `port` is `null` while the devtools are off.

## Examples

### Print how to attach

```ts
import { appDevtools } from "skathi:app";

const { enabled, port, pid } = appDevtools.info();
if (enabled) console.log(`devtools for process ${pid} on 127.0.0.1:${port}`);
```

## Limitations

- In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check.

## Related

- [appDevtools.enable() / disable()](devtools-enable.md)
- [appDevtools](app-devtools.md)
