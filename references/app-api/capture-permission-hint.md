# appCapture.permissionHint()

> Returns a sentence that tells the user where to turn a capture permission back on, or an empty string.

Source: https://skathi.land/app-api/capture-permission-hint/

- Kind: Method (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appCapture.permissionHint(source: CaptureSource): string
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `CaptureSource` | `"microphone"`, `"camera"` or `"screen_share"`, the last one being the `display-capture` permission. |

Returns: The hint, or `""` when this platform has none for the source.

## Behavior

- The sentence is in English and names the app with the window title. It is the same text a denied capture rejects with.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `microphone` | Supported | 0.2.0 | Windows and macOS: the privacy page in Settings or System Settings, with its `ms-settings:` or `x-apple.systempreferences:` link. |
| `camera` | Supported | 0.2.0 | Windows and macOS, as for the microphone. |
| `screen_share` | Partial | 0.2.0 | macOS only: the Screen & System Audio Recording page, and that the app must be reopened. |

## Examples

### Show the hint under a denied permission

```vue
<script setup lang="ts">
import { appCapture } from "skathi:app";

const mic = appCapture.permission("microphone");
const hint = mic.deniedBySystem ? appCapture.permissionHint("microphone") : "";
</script>

<template>
  <p v-if="mic.state === 'denied'">The microphone is off. {{ hint }}</p>
</template>
```

## Edge cases

- Any other source throws a `TypeError`.

## Related

- [appCapture.permission()](capture-permission.md)
- [appCapture.requestPermission()](capture-request-permission.md)
