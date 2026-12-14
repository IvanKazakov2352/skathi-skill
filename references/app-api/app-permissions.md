# appPermissions

> Reads and requests the app's access to the microphone, camera, screen capture, notifications, clipboard and location, with a fourth state, `unsupported`.

Source: https://skathi.land/app-api/app-permissions/

- Kind: Property (Permissions)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appPermissions } from "skathi:app";

readonly appPermissions.platform: string
readonly appPermissions.names: string[]
appPermissions.query(name: string): "granted" | "denied" | "prompt" | "unsupported"
appPermissions.list(): PermissionRow[]
appPermissions.request(name: string): Promise<"granted" | "denied" | "prompt" | "unsupported">
appPermissions.addEventListener("change", listener)
```

## Behavior

- The same states as `navigator.permissions.query()`, read synchronously, plus `unsupported` for a permission this platform has no switch for.
- On Windows the system never asks an unpackaged desktop app. For the microphone, Skathi asks itself with an Allow or Block dialog (Block is the default button) and keeps the answer in `permissions.json` in the storage folder. The other permissions read the system's privacy switches: `granted` or `denied`, never `prompt`.
- On macOS, the microphone, camera, screen recording and bundled app notifications use the system's own prompts and settings.
- On Linux, the desktop has no per-app microphone permission: access is the user's device permissions, or a Flatpak or Snap sandbox's own, which Skathi does not read. The microphone reads `granted` from the start and nothing is ever asked.
- In an MSIX package (`sk package`), Windows keeps a switch per app and asks itself, as macOS does: the microphone, camera, screen capture and location read the app's own entry under "Let apps access your …" instead of "Let desktop apps access …", `prompt` until the user has answered Windows' question, then `granted` or `denied`. The app's own dialog and `permissions.json` are not used. Settings lists the app there from installation when the package declares the capability (`package.windows.msix.capabilities`); otherwise Windows asks when the device first opens and lists the app after that.
- Windows notification consent uses the posting switches in System > Notifications. A packaged app reads its own Windows identity.
- Group Policy that denies a capability on Windows reads as `denied`.
- Nothing in it is reactive: listen for `change`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `microphone` | Supported | 0.2.0 | Windows: the app's own Allow or Block prompt, under the system's privacy switches; in an MSIX, Windows' own prompt. macOS: the system prompt. Linux: `granted`, with nothing to ask. |
| `camera` | Partial | 0.2.0 | Windows: the system's privacy switches, `granted` or `denied`. macOS: the system prompt. Linux: `unsupported`. |
| `display-capture` | Partial | 0.2.0 | Windows: the system's screen capture switch. macOS: Screen Recording; a grant applies after a relaunch. Linux: `unsupported`. |
| `notifications` | Partial | 0.2.0 | Windows reads the system and per-app notification switches. A macOS app bundle reports `prompt`, `granted` or `denied`. A bare macOS binary and Linux report `unsupported`. On Wayland, use `appNotifications.capabilities()` to discover a posting service. |
| `clipboard-read` | Partial | 0.2.0 | Windows: always `granted`. macOS and Linux: `unsupported`. |
| `clipboard-write` | Partial | 0.2.0 | Windows: always `granted`. macOS and Linux: `unsupported`. |
| `geolocation` | Partial | 0.2.0 | Windows: the system's location switches. macOS and Linux: `unsupported`. |

## Examples

### A permissions page

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import { appPermissions } from "skathi:app";

const rows = ref(appPermissions.list());
const refresh = () => (rows.value = appPermissions.list());
appPermissions.addEventListener("change", refresh);
onUnmounted(() => appPermissions.removeEventListener("change", refresh));
</script>

<template>
  <table>
    <tr v-for="row in rows" :key="row.name">
      <td>{{ row.name }}</td>
      <td>{{ row.state }}{{ row.deniedBySystem ? " (by the system)" : "" }}</td>
      <td><button v-if="row.canRequest" @click="appPermissions.request(row.name)">Ask</button></td>
    </tr>
  </table>
</template>
```

## Edge cases

- `SK_MEDIA_CAPTURE=deny` makes the microphone `denied` and never shows a prompt, for tests.
- Reading a permission that is `unsupported` here prints an advisory once.

## Limitations

- macOS reports states for the microphone, camera, screen recording and notifications in an app bundle. Linux reports a microphone state and returns `unsupported` for the other permissions.

## Related

- [appNotifications](app-notifications.md)
- [appPermissions.query()](permissions-query.md)
- [appPermissions.request()](permissions-request.md)
- [appPermissions.list()](permissions-list.md)
- [appPermissions change event](permissions-change.md)
- [appCapture.permission()](capture-permission.md)
