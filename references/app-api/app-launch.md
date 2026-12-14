# appLaunch

> How this process was started (command line, working folder, deep link, file arguments), the single-instance lock, and the `launch` event for later launches.

Source: https://skathi.land/app-api/app-launch/

- Kind: Property (Launch)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appLaunch } from "skathi:app";

readonly appLaunch.argv: readonly string[]
readonly appLaunch.cwd: string
readonly appLaunch.url: string | null
readonly appLaunch.paths: readonly string[]
readonly appLaunch.singleInstance: boolean
appLaunch.registerProtocol(scheme: string): void
appLaunch.unregisterProtocol(scheme: string): boolean
appLaunch.isProtocolRegistered(scheme: string): boolean
appLaunch.addEventListener("launch", listener)
```

## Behavior

- The web's `launchQueue.setConsumer()` receives the same launches as `LaunchParams` (`targetURL`, and `files` as file handles). `appLaunch` adds what a browser cannot say: the raw command line, the working folder and the lock.
- The launch identity, `"singleInstance"`, `"raiseOnSecondInstance"` and `"protocols"` are set in `sk.config.json`. See [singleInstance](../window-api/config-single-instance.md).
- Arguments and URLs come from whoever started the app: treat them as untrusted input.
- A reload is not a launch: the values stay those of the process, and no event fires.

## Examples

### Open the files the app was started with, and later ones

Needs `"singleInstance": true` for a later launch from the command line to reach this process; on macOS files opened from Finder arrive without it.

```ts
import { appLaunch, appWindow } from "skathi:app";
import type { SkLaunchEvent } from "@skathi-native/runtime";

export function handleLaunches(open: (path: string) => void): void {
  appLaunch.paths.forEach(open);
  appLaunch.addEventListener("launch", (event) => {
    (event as SkLaunchEvent).paths.forEach(open);
    appWindow.show();
  });
}
```

## Related

- [appLaunch.argv / cwd / paths](launch-argv.md)
- [appLaunch.url](launch-url.md)
- [appLaunch.singleInstance](launch-single-instance.md)
- [appLaunch launch event](launch-event.md)
- [appLaunch.registerProtocol()](launch-register-protocol.md)
