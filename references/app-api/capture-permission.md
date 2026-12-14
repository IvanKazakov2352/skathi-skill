# appCapture.permission()

> Reads the state of the microphone, camera or screen capture permission, with whether it can be requested.

Source: https://skathi.land/app-api/capture-permission/

- Kind: Method (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appCapture.permission(source: CaptureSource): CapturePermission

type CaptureSource = "microphone" | "camera" | "screen_share";

interface CapturePermission {
  state: "granted" | "denied" | "prompt" | "unsupported";
  canRequest: boolean;
  deniedBySystem: boolean;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `CaptureSource` | `"microphone"`, `"camera"` or `"screen_share"`, the last one being the `display-capture` permission. |

Returns: A fresh object, as one row of `appPermissions.list()`.

## Behavior

- `deniedBySystem` tells a system switch apart from the user's Block in the app's own microphone dialog.

## Examples

### Grey out the share button

```ts
import { appCapture } from "skathi:app";

export const canShareScreen = () => appCapture.permission("screen_share").state !== "denied";
```

## Edge cases

- Any other source throws a `TypeError`.

## Limitations

- On Linux, the microphone is `granted` (the desktop does not gate it), the camera and screen capture `unsupported`.

## Related

- [appCapture.requestPermission()](capture-request-permission.md)
- [appCapture.permissionHint()](capture-permission-hint.md)
- [appPermissions.list()](permissions-list.md)
