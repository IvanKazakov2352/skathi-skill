# appCapture.requestPermission()

> Asks for the microphone, camera or screen capture permission, as `appPermissions.request()` does.

Source: https://skathi.land/app-api/capture-request-permission/

- Kind: Method (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appCapture.requestPermission(source: CaptureSource): Promise<"granted" | "denied" | "prompt" | "unsupported">
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `CaptureSource` | `"microphone"`, `"camera"` or `"screen_share"`, the last one being the `display-capture` permission. |

Returns: A promise for the state read back after the question or the settings page.

## Behavior

- The app's own prompt where Skathi asks itself, the system prompt on macOS, or the system's settings page after a system denial. See [appPermissions.request()](permissions-request.md).
- On macOS, a Screen Recording grant made in System Settings applies only after the app is relaunched; until then the state stays `denied`.

## Examples

### Ask for screen recording, then explain

```ts
import { appCapture } from "skathi:app";

export async function askScreen(): Promise<string | null> {
  const state = await appCapture.requestPermission("screen_share");
  return state === "granted" || state === "unsupported" ? null : appCapture.permissionHint("screen_share");
}
```

## Edge cases

- Any other source rejects with a `TypeError`.

## Related

- [appCapture.permission()](capture-permission.md)
- [appCapture.permissionHint()](capture-permission-hint.md)
- [appPermissions.request()](permissions-request.md)
