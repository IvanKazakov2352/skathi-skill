# appPermissions.query()

> Returns the current state of one permission, synchronously.

Source: https://skathi.land/app-api/permissions-query/

- Kind: Method (Permissions)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appPermissions.query(name: string): "granted" | "denied" | "prompt" | "unsupported"
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | `microphone`, `camera`, `display-capture`, `notifications`, `clipboard-read`, `clipboard-write` or `geolocation`. |

Returns: The state as the system and the app's stored answer give it now.

## Behavior

- `prompt` means asking would show a question: the app's own dialog on Windows, the system's on macOS. On Linux nothing reads `prompt`.
- It reads the state each call; there is no cache to go stale.

## Examples

### Only show the call button when it can work

```ts
import { appPermissions } from "skathi:app";

export function canJoinWithAudio(): boolean {
  const state = appPermissions.query("microphone");
  return state === "granted" || state === "prompt";
}
```

## Edge cases

- Any other name throws a `TypeError`.

## Related

- [appPermissions.list()](permissions-list.md)
- [appPermissions.request()](permissions-request.md)
- [appPermissions](app-permissions.md)
