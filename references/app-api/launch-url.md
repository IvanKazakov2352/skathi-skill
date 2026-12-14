# appLaunch.url

> The deep link (`myapp://…`) this process was started for, or `null`.

Source: https://skathi.land/app-api/launch-url/

- Kind: Property (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appLaunch.url: string | null
```

## Behavior

- Set when Windows started the app for a scheme registered with `registerProtocol()` or the `"protocols"` key. The URL is taken whole from the command line, so quotes and spaces in it arrive unchanged.
- A command-line argument whose scheme is in `"protocols"` is the link too, on every platform: a Linux desktop entry for an app that also opens files passes links that way. Its text stays in `argv` as well; an argument with any other scheme is only in `argv`.
- On macOS a link to a scheme of the bundle's `CFBundleURLTypes` (`"protocols"`) arrives from the system rather than the command line: one opened while the app runs is a `launch` event, with or without `singleInstance`. macOS often sends the link that starts the app only after the app has finished launching, so it can be `appLaunch.url` or the first `launch` event. `launchQueue` gets it either way: read deep links there.
- With `singleInstance`, a link opened while the app runs arrives as a `launch` event with `source: "open-url"` and `url` instead.
- Arguments and URLs come from whoever started the app: treat them as untrusted input.

## Examples

### Route a deep link

```ts
import type { SkLaunchEvent } from "@skathi-native/runtime";
import { appLaunch } from "skathi:app";

function route(link: string | null, go: (path: string) => void): void {
  if (!link || !URL.canParse(link)) return;
  const url = new URL(link);
  const id = url.pathname.slice(1);
  if (url.protocol === "notes:" && url.hostname === "note" && /^[\w-]+$/.test(id)) go(`/note/${id}`);
}

export function deepLinks(go: (path: string) => void): void {
  route(appLaunch.url, go);
  appLaunch.addEventListener("launch", (e) => route((e as SkLaunchEvent).url, go));
}
```

## Limitations

- On Linux, no scheme is registered.

## Related

- [appLaunch.registerProtocol()](launch-register-protocol.md)
- [appLaunch launch event](launch-event.md)
- [appLaunch](app-launch.md)
