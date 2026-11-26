# appLaunch.singleInstance

> Whether this process holds the single-instance lock: `"singleInstance": true` is set and it was the first to start.

Source: https://skathi.land/app-api/launch-single-instance/

- Kind: Property (Launch)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appLaunch.singleInstance: boolean
```

## Behavior

- With `"singleInstance": true` in `sk.config.json`, a second launch hands its command line, working folder and URL to the running process and exits before it opens a window. The running one gets a `launch` event and, unless `"raiseOnSecondInstance": false`, its window is brought to the front.
- `false` when the key is not set, when the environment variable `SK_SINGLE_INSTANCE` is `0` or `off`, in the devtools inspector, or when the lock could not be taken (the app then runs as a separate instance and says why on stderr).
- The lock is per user and per app identity (`"id"`, else the app name), so two development copies of one app share it.
- It works on Windows, Linux and, macOS.

## Examples

### Say how the app was started

```ts
import { appLaunch } from "skathi:app";

console.log(appLaunch.singleInstance ? "Single instance: later launches come here." : "Running as a separate instance.");
```

## Edge cases

- A second launch that gets no answer within 5 s exits without starting a second copy; so does one that finds the lock held by a process that is not this app.
- A launch while the app is quitting waits for it to exit and then becomes the new instance.

## Related

- [appLaunch launch event](launch-event.md)
- [appLaunch](app-launch.md)
